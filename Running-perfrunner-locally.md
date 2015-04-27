This is a description on how to run perfrunner tests without Internet connectivity once everything
is setup properly.


Setting up Vagrant VMs
----------------------

As this takes a while, start with starting the VMs that will have the Couchbase nodes installed to run the perfrunner test against.

Checkout our vagrant recipes:

    git clone https://github.com/couchbaselabs/vagrants.git

Start the VMs:

    cd vagrants/3.0.2/ubuntu12
    VAGRANT_NODES=4 vagrant up

Once they are up and running slight changes are needed to make the work for perfrunner.

Perfrunner currently needs to have a root account setup. As it normally uses "couchbase" as password, we'll do the same:

The password of the vagrant user is "vagrant". Enter "couchbase" when you're asked for the new password:

    for i in 1 2 3 4; do ssh vagrant@192.168.105.10${i} 'sudo passwd root'; done 

On my machine it took about 15s to get the SSH prompts, so be partient.

Next we try out if the newly setup root account works properly and installing additional packages.
Hence the password you are prompted for is this time "couchbase":

    for i in 1 2 3 4; do ssh root@192.168.105.10${i} 'apt-get -y install numactl sysstat'; done 

That's all that's needed for the virtual machines.


Setting up the perfrunner environment
-------------------------------------

Perfrunner consists of several pieces and some need to be patched as the changes are not merged upstream yet.

### Setting up cbagent

    git clone https://github.com/couchbaselabs/cbagent.git

    cd cbagent
    git fetch ssh://vmx@review.couchbase.org:29418/cbagent refs/changes/26/50126/1 && git cherry-pick FETCH_HEAD
    git fetch ssh://vmx@review.couchbase.org:29418/cbagent refs/changes/27/50127/1 && git cherry-pick FETCH_HEAD
    cd ..

### Setting up perfrunner

    git clone https://github.com/couchbaselabs/perfrunner.git

    cd perfrunner
    git fetch ssh://vmx@review.couchbase.org:29418/perfrunner refs/changes/80/50180/1 && git cherry-pick FETCH_HEAD
    git fetch ssh://vmx@review.couchbase.org:29418/perfrunner refs/changes/81/50181/1 && git cherry-pick FETCH_HEAD

    git fetch ssh://vmx@review.couchbase.org:29418/perfrunner refs/changes/25/48925/1 && git cherry-pick FETCH_HEAD
    git fetch ssh://vmx@review.couchbase.org:29418/perfrunner refs/changes/26/48926/1 && git cherry-pick FETCH_HEAD
    git fetch ssh://vmx@review.couchbase.org:29418/perfrunner refs/changes/27/48927/1 && git cherry-pick FETCH_HEAD
    make build
    cd ..

Comment one line 241 in `perfrunner/utils/cluster.py`out:

    cm.set_data_path()
    #cm.set_services()
    cm.set_mem_quota()

Perfrunner needs to run on the modified cbagent, hence we symlink it:

    rm -Rf perfrunner/env/lib/python2.7/site-packages/cbagent
    ln -sr cbagent/cbagent perfrunner/env/lib/python2.7/site-packages/cbagent

### Setting up a seriesly server

Seriesly is used to store the metrics when they are collected.

    GOPATH=`pwd`/seriesly go get github.com/dustin/seriesly
    seriesly/bin/seriesly

### Setting up cbmonitor

cbmonitor is used to store and manage the final test output. The `make` step will take a while, grab a coffee.

    git clone https://github.com/couchbase/cbmonitor.git
    make
    make run

The make run will guide you through the initial setup. The exact username doesn't matter, feel free to choose any.

Running tests
-------------

In case your virtual machines are not running anymore, start them up again with:

    VAGRANT_NODES=4 vagrant up

Go to the directory where you've setup the perfrunner environment and start seriesly:

    cd seriesly
    bin/seriesly

In a separate terminal start cbmonitor

    cd cbmonitor
    make run

Setup the cluster for a specific test you want to run:

    cd perfrunner
   ./env/bin/python -m perfrunner.utils.cluster -c clusters/vagrant302ubuntu12.spec -t <your-test-file>

Run the actual test:

    ./env/bin/python -m perfrunner -c clusters/vagrant302ubuntu12.spec -t <your-test-file> --local --nodebug "stats.cbmonitor_host.\"localhost:8000\",stats.seriesly_host.\"localhost\""


Resetting cluster
-----------------

Once you've run a test and want to run another one, you need to clean it up. This one-liner will do it:

    for i in 1 2 3 4; do ssh root@192.168.105.10${i} '/etc/init.d/couchbase-server stop ; rm -f rm /opt/couchbase/var/lib/couchbase/ip*; rm -f /opt/couchbase/couchbase/var/lib/couchbase/config/config.dat ; rm -rf /opt/couchbase/var/lib/couchbase/data/ ; /etc/init.d/couchbase-server start'; done

In [perf run 684](http://ci.sc.couchbase.com/view/sync%20gateway/job/cen006-p0-cbsgw-real-perf/684), it was configured to use this [sync gw config template](https://gist.githubusercontent.com/tleyden/3696a6d5f507df8e7e7c/raw/6b9caa87fafe41b8c86d8cc46192695f6e6bdf7e/gistfile1.txt#) (note how it enables DCP)

How to use this:

- Create a sync gw config template based on [this template](https://github.com/couchbaselabs/perfrunner/blob/master/templates/gateload_config_template.json)
- Upload to a gist 
- Find the **raw URL** of this gist
- Go to git.io and create a shortened URL for this gist, for example: http://git.io/Np2l
- In the perfrunner build, add the parameter: gateway.config_url.Np2l  -- note that you don't put the whole git.io URL, just the tail end which has the unique id for that shortened url

For example, see the [perf run 684 params](http://ci.sc.couchbase.com/view/sync%20gateway/job/cen006-p0-cbsgw-real-perf/684)

Note that in the console logs, you can see evidence of it grabbing the custom config:

```
[17/Feb/2015 11:43:48] INFO - Downloading config: http://git.io/Np2l
[17/Feb/2015 11:43:49] INFO - Writing config to: templates/downloaded_config.json
```

## Go Module Proxy Settings

Use the following command to set the Go module proxy:

```bash
go env -w GOPROXY=https://goproxy.cn,direct
```

### Alternative Proxies

If you need a different proxy, choose one of the following:

1. `https://proxy.golang.org` (the official default)
2. `https://goproxy.io`
3. `https://mirrors.aliyun.com/goproxy/`
4. `https://goproxy.baidu.com` (this is a mirror, so confirm it is still available before relying on it)

### Does using RPC over stdio mean that every call to the plugin is blocking?

Not at all. The implementation of rpc.Server creates a goroutine for every request, so none of the calls are blocking.  See the [relevant line](https://github.com/golang/go/blob/release-branch.go1.4/src/net/rpc/server.go#L476) in the rpc package.
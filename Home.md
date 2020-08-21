Welcome to the golang-build wiki!

Setup the host env:
export GO_PATH=~/go
export PATH=$PATH:/$GO_PATH/bin

Initialize the GO mod:
go mod init ...
go get ...

Send the env in Makefile:
'go env' to find the GOPATH and GOROOT.

If have private go package, adding this:
.netrc file set up that go get ca authentication.

AND DO following: (otherwise, will hit the error to check at  https://sum.golang.org/lookup/gitlab.com/myorganisa...)
export GOPRIVATE=gitlab.<company>.com

So something as this:
GOPATH=/home/jimzen/go
GOROOT=/usr/local/go
GOPRIVATE=gitlab.zne.net
GO_PATH=/home/jimzen/go

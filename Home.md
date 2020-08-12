Welcome to the golang-build wiki!

Setup the host env:
export GO_PATH=~/go
export PATH=$PATH:/$GO_PATH/bin

Initialize the GO mod:
go mod init ...
go get ...

Send the env in Makefile:
'go env' to find the GOPATH and GOROOT.
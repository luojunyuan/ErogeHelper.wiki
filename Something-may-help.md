### Remote Debug

Install [VS Remote Debugger](https://docs.microsoft.com/en-us/visualstudio/debugger/remote-debugging?view=vs-2022) on target machine (x86 for x86 program, arm64 for arm64)

also need to set

`<OutputPath>\\192.168.x.x\Dictionary</OutputPath>` for build project on target machine. Address can be replace by machine_name:port.

Open a public user on target machine. Input the user name only when connected.

### Publish

clean pdb files by using `ls * -include *.pdb -recurse | rm`

enable 4g memory on 32 bit system `editbin /largeaddressaware ErogeHelper.exe`
### Remote Debug

`<OutputPath>\\192.168.x.x\Dictionary</OutputPath>`

Install [VS Remote Debugger](https://docs.microsoft.com/en-us/visualstudio/debugger/remote-debugging?view=vs-2022) on target machine


### Publish

clean pdb files by using `ls * -include *.pdb -recurse | rm`

enable 4g memory on 32 bit system `editbin /largeaddressaware ErogeHelper.exe`
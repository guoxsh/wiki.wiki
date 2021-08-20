# 安装
1. On Linux/macOS, in a terminal, run the following command:
```
curl -L get.web3j.io | sh
```
This script will not work if Web3j has been installed using Homebrew on macOS.
2. On Windows, in PowerShell, run the following command:
```
Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString('https://raw.githubusercontent.com/web3j/web3j-installer/master/installer.ps1'))
```
# 命令
必要文件 
```
xx.bin，xx.abi
```
```
web3j generate solidity -b D:\contract\balancer\Balancer.bin -a D:\contract\balancer\Balancer.abi -o D:\contract\balancer -p com.xx.xx
```
# 文档
[https://docs.web3j.io/latest/command_line_tools/](https://docs.web3j.io/latest/command_line_tools/)
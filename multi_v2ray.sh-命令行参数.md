### 命令模式: 
`source multi-v2ray.sh [-h|--help] [-k|--keep] [-d|--dev][-c|--code][--remove]`  

可以这样调用  
`source <(curl -sL https://git.io/fNgqx) [-h|--help] [-k|--keep] [-d|--dev][-c|--code][--remove]`

### 具体完整事例
```bash
source multi-v2ray.sh -h ##查看帮助
source multi-v2ray.sh -k ##保留配置文件来更新
source multi-v2ray.sh -c ##仅更新multi-v2ray的源码
source multi-v2ray.sh -d ##从dev分支拉取代码，一般用于开发用的新特性,不是开发不建议使用
source <(curl -sL https://git.io/fAdjn)  -d ## 完整dev分支安装url
source multi-v2ray.sh --remove ##卸载multi-v2ray及v2ray
source multi-v2ray.sh    ##全新更新， 不会保留配置文件
```

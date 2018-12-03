### 命令模式: 
`source multi-v2ray.sh [-h|--help] [-k|--keep] [-c|--code] [-f|--force] [--remove]`  

可以这样调用  
`source <(curl -sL https://git.io/fNgqx) [-h|--help] [-k|--keep] [-c|--code] [-f|--force] [--remove]`

### 具体完整事例
```bash
source multi-v2ray.sh -h ##查看帮助
source multi-v2ray.sh -k ##保留配置文件来更新
source multi-v2ray.sh -c ##仅更新multi-v2ray的源码
source multi-v2ray.sh -v [version] ##更新multi-v2ray到特定版本
source multi-v2ray.sh -f ##强制更新到master最新代码
source multi-v2ray.sh --remove ##卸载multi-v2ray及v2ray
source multi-v2ray.sh    ##全新更新， 不会保留配置文件
```

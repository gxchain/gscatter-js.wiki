### Q:能否进入页面后立刻拿到用户身份？
A:不可以，这是浏览器插件的机制，身份信息是浏览器保存的，需要等到插件加载后才能取得。所以必须先connect，再调用相应的方法。

### Q:如果插件还没加载或者安装，就调用了gxc的方法怎么办？
A:
```javascript
var gscatter,gxc
GScatterJS.gscatter.connect("Put_Your_App_Name_Here").then(connected => {
    if (!connected) {
        // User does not have GScatter Plugin installed/unlocked.
        return false;
    }

    gscatter = GScatterJS.gscatter;
    gxc = gscatter.gxc(network);

});

var yourMethods = {
    vote:function(accounts){
        return gxc.vote(accounts).then((res)=>{

        }).catch(err => {
            
        })
    }
}

// 用代理，省去重复判断的工作，当插件没有加载或者没有安装时，可以提示去安装。插件加载得比较快，一般不会存在用户操作的时候还没加载出插件的情况
var proxyYourMethods = new Proxy(yourMethods,{
    get:(target,methodName) => {
        return () => {
            if (!GScatterJS.gscatter.isExtension) {
                var flag = confirm('你还没安装插件，确认前往安装，然后回到该页面刷新')
                if (flag) {
                    // if installed, nothing hapen
                    GScatterJS.openExtensionPage()
                }
            }else{  // 已安装
                return target[methodName]
            }
        }
    }
})

vote.onclick = function () {
    proxyYourMethods.vote(['xxx'])
}
```
### Q:有demo吗？
A:[看这里](https://github.com/gxchain/gscatter-js/blob/master/mock-sites/%20core/index.html)，可以通过[puer](https://github.com/leeluolee/puer)等工具serve，不要用file://协议打开。
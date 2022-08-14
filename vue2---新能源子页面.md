Welcome to the micro-web wiki!
@[toc]
## vue2 - 新能源子页面

![\[外链图片转存失败,源站可能有防盗链机制,建议将图片保存下来直接上传(img-62Wc3oDE-1660461666429)(img/Snipaste_2022-08-10_00-01-05.png)\]](https://img-blog.csdnimg.cn/da613b6e95834d76bf78c09af91296b5.png)




![\[外链图片转存失败,源站可能有防盗链机制,建议将图片保存下来直接上传(img-Z2UmeVHv-1660461666433)(img/Snipaste_2022-08-10_00-01-54.png)\]](https://img-blog.csdnimg.cn/a71827ddeb0c4269a88947754c1de755.png)


### 一. 项目目录

- main (主应用)
- platform (发布平台)
- react15
- react16
- service (服务端)
- vue2
- vue3
- package.json
- README.md

### 二.创建项目

vue项目: 使用vue命令创建项目

```shell
$ npm install -g @vue/cli //这个是从国外下载的比较慢
$ cnpm install -g @vue/cli //这个是从镜像源下载
```

```shell
$	 vue create vue2
```

https://blog.csdn.net/weixin_44882488/article/details/124220864

react: 应用使用create app 创建

```shell
$	npm install -g create-react-app
```

```shell
$	create-react-app react16
```

https://blog.csdn.net/oowweb/article/details/114481981

新建项目目录如下:

![\[外链图片转存失败,源站可能有防盗链机制,建议将图片保存下来直接上传(img-OMau5Biz-1660461666434)(img/image-20220814114256115.png)\]](https://img-blog.csdnimg.cn/d539bc32e6224b00af1ae8490c1bd1bc.png)




然后进入`vue2` 项目中执行命令

启动项目

```shell
$	npm run server
```

![\[外链图片转存失败,源站可能有防盗链机制,建议将图片保存下来直接上传(img-tekeSHwD-1660461666435)(img/image-20220814122210164.png)\]](https://img-blog.csdnimg.cn/fdc6e4b50b084d208b52e10142dc5a1c.png)




### 三.基础配置

### 3.1 安装vue-router

```
npm install vue-router@3.5.1 --save
```



![\[外链图片转存失败,源站可能有防盗链机制,建议将图片保存下来直接上传(img-XbNbt1Dp-1660461666437)(img/image-20220814140705459.png)\]](https://img-blog.csdnimg.cn/4456f2b6a5e14575b16a1186983d09a3.png)


`router/index.js`

```js
import Vue from 'vue'
import VueRouter from 'vue-router';
import Energy from '../pages/energy';

Vue.use(VueRouter)

const routes = [ 
    {
        path:'/energy',// 新能源页面
        name:'Energy',
        component: Energy
    }
]


// 创建router实例
const router = new VueRouter({
    mode: 'hash', // 使用hash 路由
    routes
})

export default router // 暴露当前路由并导出
```



`main.js`

```
import Vue from 'vue'
import App from './App.vue'

// 引入路由
+ import router from './router';

Vue.config.productionTip = false

new Vue({
+ router,
  render: h => h(App),
}).$mount('#app')

```



`pages/energy/index.vue`

```vue
<template>
    <div>新能源</div>
</template>

<script>
export default {
    data() {
        return {
        };
    },

    components: {},

    computed: {},

    mounted: {},

    methods: {}
}

</script>
<style lang='scss' scoped>
</style>
```



访问`http://localhost:8080/#/energy`, 查看项目是否配置成功.



![\[外链图片转存失败,源站可能有防盗链机制,建议将图片保存下来直接上传(img-HGVFZD0d-1660461666438)(img/image-20220814141210576.png)\]](https://img-blog.csdnimg.cn/d54d5421d3ed40738cc2c37f8bf505de.png)




[vue2 初始化](https://github.com/dL-hx/micro-web/releases/tag/0.0.0)



### 四.项目查看

> 这里导入先前代码, 查看结果

[feat: 导入之前的项目配置(完成vue2)](https://github.com/dL-hx/micro-web/releases/tag/0.0.1)

![在这里插入图片描述](https://img-blog.csdnimg.cn/4f174ef5ce5e4670a3681c336271127e.png)




### bug

#### 1. 缺少项目包

查找原因，是因为刚创建的项目没有引入路由, `安装包之后重启`, 

> ```shell
> npm install vue-router --save
> ```

![\[外链图片转存失败,源站可能有防盗链机制,建议将图片保存下来直接上传(img-Ooxcqf2y-1660461666439)(img/image-20220814123210208.png)\]](https://img-blog.csdnimg.cn/d7cf7935f2b04a2c8353cba744263163.png)




这里重新安装还是会报错, 这里查看 `安装npm的源,并清除代理`

![\[外链图片转存失败,源站可能有防盗链机制,建议将图片保存下来直接上传(img-xNfhcG3w-1660461666440)(img/image-20220814124400998.png)\]](https://img-blog.csdnimg.cn/518a2b055eeb4673b6f26ed0b04f1ed8.png)


**首先查看当前的代理设置**

```
npm config get proxy
==> null
```

**清除代理**

```
npm config delete proxy
```

**查看机器中的`npmrc`配置**: 

这时候发现这个源有问题

![\[外链图片转存失败,源站可能有防盗链机制,建议将图片保存下来直接上传(img-LGCmBuzd-1660461666441)(img/image-20220814125236800.png)\]](https://img-blog.csdnimg.cn/bca876c937604239b68ad74a96785a6d.png)


**然后使用`nrm `方式修改镜像源**

下载 nrm：

```shell
$	npm install -g nrm
```

查看可切换的镜像源：(*表示正在使用的镜像源)

```shell
$ 	nrm ls 
```

```
* npm -------- https://registry.npmjs.org/ `官方源`
  yarn ------- https://registry.yarnpkg.com/
  cnpm ------- http://r.cnpmjs.org/       `淘宝源`
  taobao ----- https://registry.npm.taobao.org/
  nj --------- https://registry.nodejitsu.com/
  npmMirror -- https://skimdb.npmjs.com/registry/
  edunpm ----- http://registry.enpmjs.org/


```

修改镜像源, 这里推荐使用`官方源`/`淘宝源`

```shell
$	nrm use npm /nrm use taobao
```



**清除`node_modules`**,之后执行`npm install vue-router --save` , `npm install `还是报错

![\[外链图片转存失败,源站可能有防盗链机制,建议将图片保存下来直接上传(img-4sHllz6H-1660461666442)(img/image-20220814131724509.png)\]](https://img-blog.csdnimg.cn/5acdf34c5e6b4145a8acfccf2a58271b.png)


**这里是因为**

1.  vue-router4 的路由和vue-router3 的路由不太一样, 需要使用相应的包
2.  vue-router 版本比较高

一般安装旧版本即可



**运行如下命令安装指定版本**

```shell
$	npm install vue-router@3.5.1 --save-dev
```

**重新安装后, 执行`npm run serve` 项目即可重新启动**

![\[外链图片转存失败,源站可能有防盗链机制,建议将图片保存下来直接上传(img-rxC6f4A9-1660461666443)(img/image-20220814132328157.png)\]](https://img-blog.csdnimg.cn/24c1e39b99b243998366890829e01058.png)








#### 2.router与route区别


routes: 路由

router: 路由器, 路由表

参考：https://segmentfault.com/a/1190000012779120#articleHeader1  （参考本篇文章已实践并详细梳理） <br/>
ElementUI国际化链接：http://element.eleme.io/#/zh-CN/component/i18n （仅针对ElementUI组件的）<br/>
vue-i18n:https://github.com/kazupon/vue-i18n
### vue.js+vue-i18n+elementUI国际化
#### 安装vue-i18n依赖
``` javascript
npm install vue-i18n --save-dev
```
#### 目录结构如下：
![avatar](https://mirror198829.github.io/static/vue-i18n/file.png)

#### i18n文件下具体文件内容
``` javascript
//i18n.js
import Vue from 'vue'
import locale from 'element-ui/lib/locale';
import VueI18n from 'vue-i18n'
import messages from './langs'
Vue.use(VueI18n)
//vue-i18n:从localStorage中拿到用户的语言选择，如果没有，那默认中文。
const i18n = new VueI18n({
    locale: localStorage.lang || 'cn',
    messages,
})
//Element:
locale.i18n((key, value) => i18n.t(key, value)) //为了实现element插件的多语言切换
export default i18n
```
``` javascript
//en.js
import enLocale from 'element-ui/lib/locale/lang/en'
const en = {
	message:{
		'langSwitch':'中文',
		'home':'Home',
		'loginBtn':'LOGIN',
		'loginTitle':'Digital transformation',
		'loginMsg1':'Integrating AI breakthrough technology',
		'loginMsg2':'Provide the ET brain',
		'loginMsg3':'It has been widely used in many industries',
		'aboutus':'About Us',
		'hello':'hello',
		'msg':'hello'
	},
	...enLocale
}
export default en
```
``` javascript
//cn.js
import zhLocale from 'element-ui/lib/locale/lang/zh-CN'
const cn = {
	message:{
		'langSwitch':'English',
		'home':'首页',
		'loginBtn':'立即登陆',
		'loginTitle':'数字化转型专家',
		'loginMsg1':'融合AI突破性技术，解决社会和商业棘手问题',
		'loginMsg2':'提供ET大脑帮助您在复杂局面下，做出最大决策',
		'loginMsg3':'现已广泛应用于工业、城市、医疗、交通等多个行业',
		'aboutus':'关于我们',
		'hello':'你好',
		'msg':'提示'
	},
	...zhLocale
}
export default cn
```
``` javascript
//index.js
import en from './en';
import cn from './cn';
export default {
    en: en,
    cn: cn
}
```
#### main.js
``` javascript
import Vue from 'vue'
import App from './App'
import router from './router'
import ElementUI from 'element-ui'
import axios from 'axios'
import NProgress from 'nprogress'
import i18n from './i18n/i18n.js'

new Vue({
  el: '#app',
  router,
  i18n,
  components: { App },
  template: '<App/>'
})
```
#### 中英文切换
``` html
<template>
  <div>
    <div class="swtichBtn" @click="switchLang">
      <i class="fa fa-language switchLangIcon"></i>
      <a>{{$t('message.langSwitch')}}</a>
    </div>
  </div>
</template>

<script>
export default {
  name: 'langSwitch',
  data () {
    return {}
  },
  methods:{
    switchLang(){
      this.$i18n.locale = (this.$i18n.locale == 'cn')?'en':'cn'
    }
  },
  mounted(){},
  created(){}
}
</script>
```
![avatar](https://mirror198829.github.io/static/vue-i18n/switch.png)
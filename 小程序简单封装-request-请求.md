> 参考链接 [参考链接](https://www.jianshu.com/p/f9c1d2fde321) ，参考里是封装了两层，我的业务需求没有那么复杂，所以只用了一层。而且我暂时没有写异常的处理。路过的求指导 :) :) :) :)

- request.js

``` js
class Reqest {
  constructor () {
    this._baseUrl = 'http://xxx.xxx.xxx'
    this._header = { 'Content-Type': 'application/x-www-form-urlencoded' }
  }

  /**
   * GET 
   */
  get(url, data = {}, header = this._header) {
    return this.all(`${this._baseUrl}${url}`, data, header, 'GET')
  }

  /**
   * POST
   */
  post(url, data = {}, header = this._header) {
    return this.all(`${this._baseUrl}${url}`, data, header, 'POST')
  }

  /**
   * 请求
   */
  all(url, data, header, method) {
    // 加载中
    wx.showLoading({
      title: '加载中',
    })

    return new Promise((resolve, reject) => {
      wx.request({
        url: url,
        data: data,
        header: header,
        method: method,
        success: (res => {
          if (res.statusCode === 200) {
            wx.hideLoading()
            resolve(res.data)
          } else {
            reject(res)
          }
        }),
        fail: (res => {
          reject(res)
        })
      })
    })
  }
}

export default Reqest
```
- app.js

``` js
//app.js
import Request from './utils/request'

Page({
  onLaunch() {},
  request: new Request()
})
```
- 调用

``` js
const app = getApp()

onLoad () {
    app.request.get('/xxx').then(res => {
	  if (res.success) {
	    console.log(this)
	    this.setData({
	      qrcode: res.data
	    })
	  }
	}).catch(res => {
      // 异常
    })
}
```
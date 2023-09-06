# 引入peer-stream
* 使用script标签引入

在index.html中引入本地peer-stream文件

![1693879237228](https://github.com/inveta/peer-stream/assets/66298328/2dc4f6e6-5bc9-4524-b711-12fa30f1e390)


* 使用npm引入

安装依赖：npm i peer-stream

在main.js中引入peer-stream

![1693879167790](https://github.com/inveta/peer-stream/assets/66298328/39f744e7-516e-442d-b55f-59b5c43dca8f)


# 在组件中使用peer-stream

* 创建元素作为容器

![1693897372365](https://github.com/inveta/peer-stream/assets/66298328/466b3b2f-3c9d-4b17-aadb-085e09217046)

* 加载peer-stream

![1693988958081](https://github.com/inveta/peer-stream/assets/66298328/bdefcb23-2fb5-41a0-9ef1-e0046a34a817)

* 监听事件

事件种类：
- "playing":    场景开始渲染时，在该事件之后才能安全发送ps.emitMessage()。
- "suspend":    三维停止渲染时。
- "resize": video元素被拉伸时。
- "pointerlockchange":  沉浸式鼠标切换时。
- "playerqueue":    返回用户排队情况，seq表示当前排队序号。
- "playerdisconnected": signal不在线的回调事件。

![1693897733683](https://github.com/inveta/peer-stream/assets/66298328/fa2d911b-1754-43c1-a7f8-ef1ed9c24708)

* 接收消息

![1693897806225](https://github.com/inveta/peer-stream/assets/66298328/0a46bdc6-4c1f-4c91-932c-959407ae5186)

* 发送消息

![1693897916875](https://github.com/inveta/peer-stream/assets/66298328/6b8ffb8a-641e-409e-8ede-5ee42ce6c185)

全部代码

![1693898347097](https://github.com/inveta/peer-stream/assets/66298328/440da42c-0c98-4d03-8844-18c5214d606c)





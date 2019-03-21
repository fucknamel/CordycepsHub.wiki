# 管理员登陆
http://www.cordycepshub.com/manage/user/login.do  
**/manage/user/login.do**  
> request:POST
```html
username
password
```
> response

success
```html
{
    "status": 0,
    "msg": "登陆成功",
    "data":{
        id": 1,
        "username": "admin",
        "password": "",
        "email": "admin@cordyceps.com",
        "phone": "13888888888",
        "question": "问题",
        "answer": " 问题的答案",
        "role": 0,
        "createTime": 1552504544000,
        "updateTime": 1552504546000
    }
}
```
fail
```html
{
    "status": 1,
    "msg": "密码错误"
}
```
---
# 上传图片
http://www.cordycepshub.com/manage/product/upload.do  
**/manage/product/upload.do**  
> request:POST
```html
<form name="form2" action="/manage/product/upload.do" method="post"  enctype="multipart/form-data">
    <input type="file" name="upload_file">
    <input type="submit" value="upload"/>
</form>
```
> response

success
```html
{
    "status": 0,
    "data":{
        "uri": "07e3a80a-4472-42c8-812e-8d0c5a0bc68d.png",
        "url": "http://img.cordycepshub.com/07e3a80a-4472-42c8-812e-8d0c5a0bc68d.jpg"
    }
}
```
fail
```html
status != 0的时候
```
---
# 上传产品
http://www.cordycepshub.com/manage/product/save.do  
**/manage/product/save.do**  
> request:POST
```html
categoryId
diggerId
length
weight
price
status
detail
subtitle
mainImage
subImages
```
> response

success
```html
{
    "status": 0,
    "data": "更新产品成功"
}

或


{
    "status": 0,
    "data": "新增产品成功"
}
```
fail
```html
{
    "status": 1,
    "data": "更新产品失败"
}
```
---
# 无权限验证上传图片
http://www.cordycepshub.com/product/upload.do  
**/product/upload.do**  
> request:POST
```html
<form name="form2" action="/manage/product/upload.do" method="post"  enctype="multipart/form-data">
    <input type="file" name="upload_file">
    <input type="submit" value="upload"/>
</form>
```
> response

success
```html
{
    "status": 0,
    "data":{
        "uri": "07e3a80a-4472-42c8-812e-8d0c5a0bc68d.png",
        "url": "http://img.cordycepshub.com/07e3a80a-4472-42c8-812e-8d0c5a0bc68d.jpg"
    }
}
```
fail
```html
status != 0的时候
```
---
### 1.登录

### Request

* Method:POST
* URL:`/user/login`
* Parameters:`username,password`

### Response

* success

  ```{
  {
  	"code": 0,
  	"data": {
  		"id": 2,
  		"username": "user1"
  		"password": "",
  		"email": "user1@csu.edu.cn",
  		"phone": "16511451145",
  		"question": "问题",
  		"answer": "答案",
  		"role": 1
  	},
  	"message": "登录成功"
  }
  
  ```

* failure

  ```
  {
  	"code": 1,
  	"message": "登陆失败"
  }
  ```



### 2.注册

### Request

* Method:POST
* URL:`/user/register`
* Parameters:`username,password,email,phone,question,answer`

### Response

* success

  ```{
  {
  	"code": 0,
  	"message": "SUCCESS"
  }
  
  ```

* failure

  ```
  {
  	"code": 1,
  	"message": "用户名已存在"
  }
  ```



### 3.检查用户相关字段是否可用（注册时使用）

### Request

* Method:POST
* URL:`/user/check_field`
* Parameters:`fieldName,fieldValue`

### Response

* success

  ```{
  {
  	"code": 0,
  	"message": "SUCCESS"
  }
  
  ```

* failure

  ```
  {
  	"code": 1,
  	"message": "用户名已存在"
  }
  ```



### 4.获取登录用户信息

### Request

* Method:POST
* URL:`/user/get_user_info`
* Parameters:`无`

### Response

* success

  ```{
  {
  	"code": 0,
  	"data": {
  		"id": 2,
  		"username": "user1"
  		"password": "",
  		"email": "user1@csu.edu.cn",
  		"phone": "16511451145",
  		"question": "问题",
  		"answer": "答案",
  		"role": 1
  	},
  	"message": "SUCCESS"
  }
  
  ```

* failure

  ```
  {
  	"code": 1,
  	"message": "用户未登录"
  }
  ```



### 5.忘记密码

### Request

* Method:POST
* URL:`/user/get_forget_question`
* Parameters:`username`

### Response

* success

  ```{
  {
  	"code": 0,
  	"message": "SUCCESS",
  	"data": "a"
  }
  
  ```

* failure

  ```
  {
  	"code": 1,
  	"message": "该用户不存在或没有设置忘记密码问题"
  }
  ```



### 6.提交忘记密码的答案

### Request

* Method:POST
* URL:`/user/check_forget_answer`
* Parameters:`username,question,answer`

### Response

* success

  ```{
  {
  	"code": 0,
  	"message": "SUCCESS",
  	"data": "055dab78-7664-44a6-ac2a-29205c934db23"
  }
  
  ```

* failure

  ```
  {
  	"code": 1,
  	"message": "答案错误"
  }
  ```



### 7.通过忘记密码问题答案重置密码

### Request

* Method:POST
* URL:`/user/reset_forget_password`
* Parameters:`username,newPassword,forgetToken`

### Response

* success

  ```{
  {
  	"code": 0,
  	"message": "SUCCESS"
  }
  
  ```

* failure

  ```
  {
  	"code": 1,
  	"message": "token不存在或已过期"
  }
  ```



### 8.登录状态重设密码

### Request

* Method:POST
* URL:`/user/reset_password`
* Parameters:`oldPassword,newPassword`

### Response

* success

  ```{
  {
  	"code": 0,
  	"message": "SUCCESS"
  }
  
  ```

* failure

  ```
  {
  	"code": 1,
  	"message": "重设密码失败"
  }
  ```



### 9.登录状态修改个人信息

### Request

* Method:POST
* URL:`/user/update_info`
* Parameters:`username,password,email,phone,question,answer`

### Response

* success

  ```{
  {
  	"code": 0,
  	"message": "SUCCESS"
  }
  
  ```

* failure

  ```
  {
  	"code": 1,
  	"message": "修改个人信息失败"
  }
  ```



### 10.退出登录

### Request

* Method:POST
* URL:`/user/logout`
* Parameters:`无`

### Response

* success

  ```{
  {
  	"code": 0,
  	"message": "SUCCESS"
  }
  
  ```

* failure

  ```
  {
  	"code": 1,
  	"message": "服务器异常"
  }
  ```


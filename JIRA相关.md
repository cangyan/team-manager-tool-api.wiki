# 模糊搜索jira号查询jira相关信息
## 路由
tool/v1/jiraIssue
## 请求
### 方法
`GET`
### 参数
- query string 查询jira号字符串
## 响应
```
{
    "status": 200,
    "message": "success",
    "data": {
        "count": 3,
        "issues": [
            {
                "key": "FFWORKFLOW-5548",
                "keyHtml": "FFWORKFLOW-5548",
                "img": "/secure/viewavatar?size=xsmall&avatarId=10806&avatarType=issuetype",
                "summary": "imc五期需求",
                "summaryText": "imc五期需求"
            }
        ]
    }
}
```

# 模糊搜索人名查询用户信息
## 路由
## 请求
### 方法
### 参数
## 响应

# jira号查询对应bug信息
## 路由
## 请求
### 方法
### 参数
## 响应


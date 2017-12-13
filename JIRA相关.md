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
                "key": "FFWORKFLOW-*",
                "keyHtml": "FFWORKFLOW-*",
                "img": "****",
                "summary": "N期需求",
                "summaryText": "N期需求"
            }
        ]
    }
}
```

# 模糊搜索人名查询用户信息
## 路由
tool/v1/jiraMember
## 请求
### 方法
`GET`
### 参数
- query string 查询jira用户字符串
## 响应
```
{
    "status": 200,
    "message": "created",
    "data": {
        "count": 3,
        "issues": [
            {
                "self": "http://jira.ffan.biz/rest/api/2/user?username=***",
                "key": "***",
                "name": "***",
                "emailAddress": "***@domain.com",
                "avatarUrls": {
                    "48x48": "http://jira.ffan.biz/secure/useravatar?ownerId=***&avatarId=11137",
                    "24x24": "http://jira.ffan.biz/secure/useravatar?size=small&ownerId=***&avatarId=11137",
                    "16x16": "http://jira.ffan.biz/secure/useravatar?size=xsmall&ownerId=***&avatarId=11137",
                    "32x32": "http://jira.ffan.biz/secure/useravatar?size=medium&ownerId=***&avatarId=11137"
                },
                "displayName": "***",
                "active": true,
                "timeZone": "Asia/Shanghai",
                "locale": "zh_CN"
            }
        ]
    }
}
```

# jira号查询对应bug信息
## 路由
tool/v1/jiraDetail
## 请求
### 方法
`GET`
### 参数
- jira_id string jira id
## 响应
```
{
    "status": 200,
    "message": "created",
    "data": {
        "self": "http://jira.ffan.biz/rest/api/2/issue/124256",
        "key": "FFWORKFLOW-***",
        "fields": {
            "issuetype": {}
        },
        "status": {},
        "project": {},
        "issuelinks": {},
        "issuetype": {},
        "creator": {},
        "reporter": {},
        "assignee": {}
    }
}
```


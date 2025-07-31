Welcome to the nextjs_supabase_google_auth wiki!

下面是根据您提供的 Next.js + Supabase 项目梳理出的三个 Mermaid 时序图，分别对应客户端登录、服务端登录以及获取用户信息并登出流程。您可以将这些 Mermaid 代码复制到支持 Mermaid 的编辑器（例如 VS Code 插件或在线工具）中渲染出具体图形。

---

### 1. 客户端登录流程

```mermaid
sequenceDiagram
    participant User as 用户
    participant Client as /login/client 页面
    participant SA_Login as Server Action: login()
    participant Supabase as Supabase 服务
    participant Google as 谷歌 OAuth

    User->>Client: 点击按钮
    Client->>Client: setIsLoading(true)
    Client->>SA_Login: 调用 login() Server Action
    note right of SA_Login: Server Action 在服务器上运行
    SA_Login->>Supabase: auth.signInWithOAuth(provider="google", redirectTo)
    Supabase-->>SA_Login: 返回 data.url
    SA_Login->>Client: redirect(data.url)
    Client->>Google: 跳转到 Google 授权页面
    Google-->>/auth/callback: 回调并附带 code
    /auth/callback->>Supabase: exchangeCodeForSession(code)
    Supabase-->>/auth/callback: 返回 session
    /auth/callback->>User: 重定向到首页
```

---

### 2. 服务端登录流程

```mermaid
sequenceDiagram
    participant User as 用户
    participant Browser as 浏览器
    participant SA_Login as Server Action: login()
    participant Supabase as Supabase 服务
    participant Google as 谷歌 OAuth

    User->>Browser: 点击 submit 按钮
    Browser->>SA_Login: 提交表单 (POST)
    SA_Login->>Supabase: auth.signInWithOAuth(provider="google", redirectTo)
    Supabase-->>SA_Login: 返回 data.url
    SA_Login->>Browser: redirect(data.url)
    Browser->>Google: 跳转到 Google 授权页面
    Google-->>/auth/callback: 回调并附带 code
    /auth/callback->>Supabase: exchangeCodeForSession(code)
    Supabase-->>/auth/callback: 返回 session
    /auth/callback->>Browser: 重定向到首页
    Browser->>User: 渲染首页
```

---

### 3. 获取用户信息并登出流程

```mermaid
sequenceDiagram
    participant User as 用户
    participant UserPage as /user/client 页面
    participant SA_GetInfo as Server Action: getUserInfo()
    participant SA_Logout as Server Action: logout()
    participant Route_SignOut as 路由处理器 /auth/signout
    participant Supabase as Supabase 服务

    %% 获取用户信息
    UserPage->>SA_GetInfo: useEffect 调用 getUserInfo()
    SA_GetInfo->>Supabase: auth.getSession() / auth.getUser()
    Supabase-->>SA_GetInfo: 返回 session 和 user 信息
    SA_GetInfo-->>UserPage: 返回 { hasSession, user, ... }
    UserPage->>User: 渲染用户信息或未登录提示

    alt 用户点击“退出登录-使用 server action”
        User->>UserPage: 点击按钮
        UserPage->>SA_Logout: useTransition 调用 logout()
        SA_Logout->>Supabase: auth.getUser(), auth.signOut()
        Supabase-->>SA_Logout: 完成登出
        SA_Logout->>UserPage: redirect('/')
        UserPage->>User: 重定向到首页
    else 用户点击“退出登录-使用 api”
        User->>UserPage: 点击按钮
        UserPage->>Route_SignOut: fetch('/auth/signout', POST)
        Route_SignOut->>Supabase: auth.getUser(), auth.signOut()
        Supabase-->>Route_SignOut: 完成登出
        Route_SignOut->>UserPage: 302 Redirect
        UserPage->>User: router.push('/')
    end
```

这些时序图展示了用户操作与 Next.js Server Action、Supabase 服务之间的交互过程。希望对您理解项目流程有帮助。


## 拦截器使用
SRouter 的所有拦截器均在主线程执行, 提供了**静态**和**动态**两种添加方式

### 拦截器的定义
拦截器的定义需要实现 IInterceptor 接口
```
public class PermissionInterceptor implements IInterceptor {

    @Override
    public void intercept(@NonNull Chain chain) {
        // 责任链上下文 ChainContext
        ChainContext chainContext = chain.chainContext();
        // 路由发起时的 Context
        Context context = chainContext.getBaseContext();
        // 上游分发的 Request
        Request request = chainContext.request;
        // 向下分发
        chain.dispatch();
    }

}
```
- Chain: 描述分发的责任链
- Chain.chainContext(): 获取责任链的上下文
  - 通过上下文对象可以获取上游的所有数据
- chain.dispatch(): 若需要继续往下分发, 需要主动调用该方法

拦截器实现完成之后, 还可以选择**使用 @RouteInterceptor 标注, 拓展拦截器优先级排序的功能支持**, 如下所示
```
@RouteInterceptor(
        value = ModuleConstants.Personal.PERMISSION_INTERCEPTOR,
        priority = 2
)
public class PermissionInterceptor implements IInterceptor {
      ......
}
```
- **value: 拦截器的唯一标识符 URI**
- **priority: 拦截器的优先级**
  - range in [0, 10] 逐级递增, 路由跳转时会根据优先级进行排序

### 拦截器的添加
SRouter 提供了 **动态** 和 **静态** 两种方式进行拦截器的添加

#### 1. 静态添加
静态拦截器集成到了 @Route 注解中, 凡是可使用 @Route 的地方均提供静态拦截器的支持
```
@Route(
        authority = ModuleConstants.Personal.NAME,
        path = ModuleConstants.Personal.PERSONAL_ACTIVITY,
        // 指定跳转到该页面, 要经过的拦截器
        interceptorURIs = [ModuleConstants.App.PERMISSION_INTERCEPTOR],
        desc = "个人中心页面"
)
class PersonalActivity : AppCompatActivity() {
}
```
静态拦截器集成到了 @RouteMethod 注解中, 凡是可使用 @RouteMethod 的地方均提供静态拦截器的支持
```
public interface RouteApi {
    @RouteMethod(
            authority = ModuleConstants.Personal.NAME,
            path = ModuleConstants.Personal.PERSONAL_ACTIVITY,
	    // 在方法注解中添加静态拦截器
            interceptorURIs = ModuleConstants.Personal.PERMISSION_INTERCEPTOR
    )
    ICall personalCenter(
            Context context,
            @QueryParam(key = "content") String content,
            @RequestCode int requestCode,
            @Flags int flags
    );
}
```

#### 2. 动态添加
动态添加是指在路由寻址时动态添加的拦截器的方式
- 支持添加拦截器对象
  - 直接添加拦截器对象, 不支持优先级排序
- 支持通过拦截器 URI 添加拦截器
  - **通过 URI 添加的拦截器, 可以享受优先级排序**
```
SRouter.request(xxx, xxx)
        // 动态添加拦截器对象
        .addInterceptor(new PermissionInterceptor())
        // 动态添加拦截器的 URI
        .addInterceptorURI(ModuleConstants.Personal.PERMISSION_INTERCEPTOR)
        ......
```

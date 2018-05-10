## Base类使用说明：对Activity,Fragment,FragmentActivity,RecyclerAdapter的封装使用
-----
* [1.BaseActivity](#1) 

<h4 id="1">1.BaseActivity</h4> 

``` java 

```
### BaseActivity: <br>
1.相关参数设置
``` java
 @Override
    public void initParms(Bundle parms) {
        //此属性设置与状态栏相关
        setAllowFullScreen(true);//是否允许全屏true
        setScreenRoate(false);//是否允许屏幕旋转false
        setSteepStatusBar(false);//是否设置沉浸状态栏true
        setSetActionBarColor(true, R.color.system_bar_color);//设置状态栏主题颜色true
    }
``` 
2.绑定布局 <br>
``` java
    @Override
    public View bindView() {
        //View view = LayoutInflater.from(mContext).inflate(R.layout.test_layout,null)
        //return null;
        return null;
    }
或者 
    @Override
    public int bindLayout() {
        return R.layout.test_activity;
    }
``` 
3.绑定控件
``` java
    @Override
    public void initView(View view) { 
        TextView test1 = findViewById(R.id.test1);
        TextView test2 = findViewById(R.id.test2);
        TextView test3 = findViewById(R.id.test3);
    }
``` 
4.绑定监听
``` java 
    @Override
    public void setListener() {
        //此处不绑定监听，widgetClick()方法不会响应
        test1.setOnClickListener(this);
        test2.setOnClickListener(this);
        test3.setOnClickListener(this);
    }
``` 
5.逻辑操作
``` java 
    @Override
    public void doBusiness(Context mContext) {
        //这里操作逻辑等..
        test1.setText("测试");
    }
```
6.点击事件操作
``` java 
    @Override
    public void widgetClick(View v) {
        switch (v.getId()){
            case R.id.test1:
                startActivity(new Intent(mContext,Test1Actvity.class));
                break;
            case R.id.test2:
                startActivity(new Intent(mContext,Test2Actvity.class));
                break;
            case R.id.test3:
                startActivity(new Intent(mContext,Test3Actvity.class));
                break;
        }
    }
``` 
7.其余方法：
``` java 
    /**
     * [页面跳转]
     * @param clz 跳转到目标的页面
     */
    public void startActivity(Class<?> clz) {
        startActivity(new Intent(BaseActivity.this,clz));
    }
/**
```

``` java
    /**
     * [携带数据的页面跳转]
     * @param clz
     * @param bundle
     */
    public void startActivity(Class<?> clz, Bundle bundle) {
        Intent intent = new Intent();
        intent.setClass(this, clz);
        if (bundle != null) {
            intent.putExtras(bundle);
        }
        startActivity(intent);
    }
```
``` java
    /**
     * [含有Bundle通过Class打开编辑界面]
     * @param cls
     * @param bundle
     * @param requestCode
     */
    public void startActivityForResult(Class<?> cls, Bundle bundle, int requestCode) {
        Intent intent = new Intent();
        intent.setClass(this, cls);
        if (bundle != null) {
            intent.putExtras(bundle);
        }
        startActivityForResult(intent, requestCode);
    }
```
``` java 
    /**
     * [吐出Toast]
     * @param msg
     */
    protected void showToast(String msg){
        if(Fyl.isShowToast){
            if(null!=getApplicationContext()){
                Toast.makeText(mContext,msg, Toast.LENGTH_SHORT).show();
            }
        }
    }
```
``` java
    /**
     * [打印日志]
     * @param msg
     */
    public static final String TAG1 = "BaseActivity";
    protected void showLog(String msg){
        if(Fyl.isShowLog){
            Log.i(TAG1,msg);
        }
    }
```

[详细demo](https://github.com/YLAndsoft/BaseProject/blob/master/app/src/main/java/pro/base/com/baseproject/demo1/activity/TestBaseActivity.java)
### BaseFragment: <br>
1.绑定布局：
``` java
    @Override
    public View bindView() {
        //View inflate = LayoutInflater.from(mContext).inflate(R.layout.test, null);
        return null;
    }

    @Override
    public int bindLayout() {
        return R.layout.sy_activity;
    }
```
2.绑定控件：
``` java 
    @Override
    protected void initView() {
        //x.view().inject(this,mContextView);
    }
```
3.逻辑操作：
``` java 
    @Override
    protected void initData() {
     //逻辑操作
    }
``` 
4.点击事件操作：
``` java 
    @Override
    public void widgetClick(View v) {
       //点击事件操作，同BaseActivity
    }
```
[具体使用详见demo](https://github.com/YLAndsoft/BaseProject/blob/master/app/src/main/java/pro/base/com/baseproject/demo1/fragment/SYFragment.java)
 <br>
### MenuFragmentActivity: 
[具体使用详见demo](https://github.com/YLAndsoft/BaseProject/blob/master/app/src/main/java/pro/base/com/baseproject/demo1/fragment/DemoActivity.java)
 <br>
### BaseLazyLoadFragment: 
[具体使用详见demo](https://github.com/YLAndsoft/BaseProject/blob/master/app/src/main/java/pro/base/com/baseproject/demo1/fragment/SYTabItemFragment.java)



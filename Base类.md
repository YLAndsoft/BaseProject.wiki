## Base类使用说明：对Activity,Fragment,FragmentActivity,RecyclerAdapter的封装使用
-----
* 1.BaseActivity：
   * [1.1.相关参数设置](#1.1) 
   * [1.2.绑定布局](#1.2) 
   * [1.3.绑定控件](#1.3) 
   * [1.4.绑定监听](#1.4) 
   * [1.5.逻辑操作](#1.5) 
   * [1.6.事件操作](#1.6) 
   * [1.7.其他方法](#1.7) 
* 2.BaseFragment：
   * [2.1.绑定布局](#1.2) 
   * [2.2.绑定控件](#1.3) 
   * [2.4.逻辑操作](#2.5) 
   * [2.5.事件操作](#1.6) 
   * [2.6.其他方法](#2.7) 
* 3.BaseFragmentActivity：
   * [方法同BaseActivity](#00) 
* 4.MenuFragmentActivity: 
[具体使用详见demo](https://github.com/YLAndsoft/BaseProject/blob/master/app/src/main/java/pro/base/com/baseproject/demo1/fragment/DemoActivity.java)
* 5.BaseLazyLoadFragment:
[具体使用详见demo](https://github.com/YLAndsoft/BaseProject/blob/master/app/src/main/java/pro/base/com/baseproject/demo1/fragment/SYTabItemFragment.java)
* 6.BaseRecyclerAdapter:
[具体使用详见demo](https://github.com/YLAndsoft/BaseProject/blob/master/app/src/main/java/pro/base/com/baseproject/demo7/BaseRecyclerActivity.java)


### BaseActivity:
<h4 id="1.1">1.1.相关参数设置</h4> 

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
<h4 id="1.2">1.2.绑定布局</h4> 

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
<h4 id="1.3">1.3.绑定控件</h4> 

``` java
    @Override
    public void initView(View view) { 
        TextView test1 = findViewById(R.id.test1);
        TextView test2 = findViewById(R.id.test2);
        TextView test3 = findViewById(R.id.test3);
    }
``` 
<h4 id="1.4">1.4.绑定监听</h4> 

``` java 
    @Override
    public void setListener() {
        //此处不绑定监听，widgetClick()方法不会响应
        test1.setOnClickListener(this);
        test2.setOnClickListener(this);
        test3.setOnClickListener(this);
    }
``` 
<h4 id="1.5">1.5.逻辑操作</h4> 

``` java 
    @Override
    public void doBusiness(Context mContext) {
        //这里操作逻辑等..
        test1.setText("测试");
    }
```
<h4 id="1.6">1.6.事件操作</h4> 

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
<h4 id="1.7">1.7.其他方法</h4> 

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

<h4 id="2.5">2.5.逻辑操作</h4> 

``` java 
    @Override
    protected void initData() {
     //逻辑操作
    }
``` 
<h4 id="2.7">2.7.其他方法</h4> 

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
[具体使用详见demo](https://github.com/YLAndsoft/BaseProject/blob/master/app/src/main/java/pro/base/com/baseproject/demo1/fragment/SYFragment.java)
 <br>
### MenuFragmentActivity: 
[具体使用详见demo](https://github.com/YLAndsoft/BaseProject/blob/master/app/src/main/java/pro/base/com/baseproject/demo1/fragment/DemoActivity.java)
 <br>
### BaseLazyLoadFragment: 
[具体使用详见demo](https://github.com/YLAndsoft/BaseProject/blob/master/app/src/main/java/pro/base/com/baseproject/demo1/fragment/SYTabItemFragment.java)



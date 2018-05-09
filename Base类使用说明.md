## Base类使用说明 <br>
-----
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
        return LayoutInflater.from(mContext).inflate(R.layout.test_layout,null);;
    }
或者 <br>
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


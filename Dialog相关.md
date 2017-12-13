## 设置dialog全屏

原理：通过修改window对象修改。

Dialog  getWindow() 获取;<br />
Activity  getWindow() 获取;<br />
Fragment  getActivity().getWindow()获取; <br />
DialogFragment getDialog().getWindow()获取;

### 继承Dialog中的修改
//public static final int FILL_PARENT = -1;<br />
//public static final int MATCH_PARENT = -1;<br />
//public static final int WRAP_CONTENT = -2;<br />
dialog.getWindow().setBackgroundDrawable(new ColorDrawable(Color.TRANSPARENT));//注意此处<br />
dialog.setContentView(textView, new ViewGroup.LayoutParams(-2, -2));<br />
//setLayout必须 在 setContentView之后, 调用;并且 setBackgroundDrawable 必须设置<br />
dialog.getWindow().setLayout(-1, -2);
//这里的-1,-2可以设置为任意高度;<br />

### 继承FragmentDialog中的修改
public View onCreateView(LayoutInflater inflater, @Nullable ViewGroup container, @Nullable Bundle savedInstanceState) {<br />
    final Window window = getDialog().getWindow();<br />
    View view = inflater.inflate(R.layout.dialog_fragment_layout,  ((ViewGroup) <br />window.findViewById(android.R.id.content)), false);//需要用android.R.id.content这个view<br />
    window.setBackgroundDrawable(new ColorDrawable(Color.TRANSPARENT));//注意此处<br />
    window.setLayout(-1, -2);<br />
    return view;<br />
}<br />

# window属性相关
mWindow = getDialog().getWindow();<br />
//无标题<br />
mWindow.requestFeature(Window.FEATURE_NO_TITLE);//必须放在setContextView之前调用<br />
rootView = (ViewGroup) inflater.inflate(R.layout.rsen_base_dialog_fragment_layout,<br />
(ViewGroup) mWindow.findViewById(android.R.id.content));<br />
//透明状态栏<br />
mWindow.addFlags(WindowManager.LayoutParams.FLAG_TRANSLUCENT_STATUS);<br />
//退出,进入动画<br />
mWindow.setWindowAnimations(getAnimStyles());<br />
//清理背景变暗 <br />
mWindow.clearFlags(WindowManager.LayoutParams.FLAG_DIM_BEHIND);<br />
//点击window外的区域 是否消失<br />
getDialog().setCanceledOnTouchOutside(canCanceledOnOutside());<br />
//是否可以取消,会影响上面那条属性<br />
setCancelable(canCancelable());<br />
//window外可以点击,不拦截窗口外的事件<br />
mWindow.addFlags(WindowManager.LayoutParams.FLAG_NOT_TOUCH_MODAL);<br />
//设置背景颜色,只有设置了这个属性,宽度才能全屏MATCH_PARENT<br />
mWindow.setBackgroundDrawable(new ColorDrawable(Color.TRANSPARENT));<br />
WindowManager.LayoutParams mWindowAttributes = mWindow.getAttributes();<br />
mWindowAttributes.width = getWindowWidth();//这个属性需要配合透明背景颜色,才会真正的 MATCH_PARENT<br />
mWindowAttributes.height = WindowManager.LayoutParams.WRAP_CONTENT;<br />
//gravity<br />
mWindowAttributes.gravity = getGravity();<br />
mWindow.setAttributes(mWindowAttributes);<br />
//没啦,更多属性可以在API文档里面查看.<br />

# 资料[dialog设置全屏（csdn）](http://blog.csdn.net/angcyo/article/details/50613084)
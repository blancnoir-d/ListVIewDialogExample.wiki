## 1. gradle(app) dependencies에 추가
[Butter Knife](http://jakewharton.github.io/butterknife/)
~~~
compile 'com.jakewharton:butterknife:8.8.1'
annotationProcessor 'com.jakewharton:butterknife-compiler:8.8.1'
~~~

## 2. import butternife
`import butterknife.BindView;`

## 3. @BindView
~~~
@BindView(R.id.bt_main_show_dialog)
Button btMainShowDialog;`
~~~
## 4. onCreate안에 아래 바인딩 함수 
~~~
ButterKnife.bind(this);
~~~
## 5. 이벤트 
~~~
 btMainShowDialog.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {

            }
        });

        // 자바 람다를 쓰기 위해서는 gradle에 코드 추가해야 함.
        btMainShowDialog.setOnClickListener(v1 ->{

        });
~~~

# 🏷️ Login & Register
### 📗 로그인
- 로그인 시 Authentication의 저장된 데이터 값(UID)과 비교 후 등록된 정보와 일치할 때 로그인 허용
- 등록된 정보와 다를 경우 에러 메시지를 발생
- 로그인 성공 시 메인 페이지(콕 찌르기 & 편지)로 이동

### 📘 Code
<details>
<summary>MainActivity2.kt</summary> 

```
class MainActivity2 : AppCompatActivity() {
    private lateinit var binding: ActivityMainBinding

    //nullable한 FirebaseAuth 객체 선언
    var auth: FirebaseAuth? = null
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main2)
        //auth 객체 초기화
        auth = FirebaseAuth.getInstance()
        //log_btn 뷰 바인딩
        val logBtn: Button = findViewById(R.id.log_btn)
        logBtn.setOnClickListener {
            signingEmail()
        }

        var text: TextView = findViewById(R.id.text1)

//        로그인 페이지 이동
        val Join: Button = findViewById(R.id.Join)
        Join.setOnClickListener {
            val intent = Intent(this, MainActivity3::class.java)
            startActivity(intent)
        }
//        팝업창 조건 설정
        text.setOnClickListener {
            var con_1 = dialog(this)
            con_1.showDialog()
        }

        //편지GIF 실행
        showLetter();
    } //onCreate

    //편지GIF 메서드
    fun showLetter() {
        val imageView: ImageView = findViewById(R.id.imageView2)
        Glide.with(this).load(R.drawable.letter).into(imageView)
    }

    override fun onStart() {
        super.onStart()
        moveMainPage(auth?.currentUser)
    }

    //signIn(로그인) 함수
    fun signingEmail() {
        //id_text 뷰 바인딩
        var idText: TextView = findViewById(R.id.id_text)
        //pw_text 뷰 바인딩
        var pwText: TextView = findViewById(R.id.pw_text)

        auth?.signInWithEmailAndPassword(idText.text.toString(), pwText.text.toString())
            ?.addOnCompleteListener { task ->
                if (task.isSuccessful) {
                    //로그인(아이디와 패스워드 성공) 처리
                    moveMainPage(task.result.user)
                } else if (task.exception?.message.isNullOrEmpty()) {
                    //에러 메세지 출력 - 로그인 실패(틀릴시)
                    Toast.makeText(this, task.exception?.message, Toast.LENGTH_LONG).show()
                } else {
                    //에러 메세지 출력 - 로그인 실패(틀릴시)
                    Toast.makeText(this, task.exception?.message, Toast.LENGTH_LONG).show()
                }
            }
    }

    fun moveMainPage(user: FirebaseUser?) {
        if (user != null) {
            startActivity(Intent(this, Main_page1::class.java))
            finish()
        }
    }
}
```
</details>

<details>
<summary>activity_main2.xml</summary> 

```
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="@drawable/wallpaper">

    <ImageView
        android:id="@+id/imageView2"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        app:layout_constraintBottom_toTopOf="@+id/Login"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        app:srcCompat="@android:drawable/alert_dark_frame" />

    <TextView
        android:id="@+id/Login"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginBottom="388dp"
        android:fontFamily="@font/bemin"
        android:text="로그인"
        android:textColor="#FFFFFF"
        android:textSize="40sp"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent" />


    <com.google.android.material.textfield.TextInputLayout
        style="@style/Widget.MaterialComponents.TextInputLayout.OutlinedBox"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginBottom="10dp"
        app:endIconMode="clear_text"
        app:layout_constraintBottom_toTopOf="@+id/textInputLayout"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent">

        <EditText
            android:id="@+id/id_text"
            android:layout_width="261dp"
            android:layout_height="50dp"
            android:background="@drawable/border"
            android:ems="10"
            android:fontFamily="@font/bemin"
            android:hint="ID"
            android:inputType="textPersonName" />
    </com.google.android.material.textfield.TextInputLayout>

    <com.google.android.material.textfield.TextInputLayout
        style="@style/Widget.MaterialComponents.TextInputLayout.OutlinedBox"
        android:id="@+id/textInputLayout"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginBottom="19dp"
        app:passwordToggleEnabled="true"
        app:layout_constraintBottom_toTopOf="@+id/log_btn"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent">

        <EditText
            android:id="@+id/pw_text"
            android:layout_width="261dp"
            android:layout_height="50dp"
            android:background="@drawable/border"
            android:ems="10"
            android:fontFamily="sans-serif-black"
            android:hint="Password"
            android:inputType="textPassword"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintStart_toStartOf="parent" />
    </com.google.android.material.textfield.TextInputLayout>

    <androidx.appcompat.widget.AppCompatButton
        android:id="@+id/log_btn"
        android:layout_width="268dp"
        android:layout_height="42dp"
        android:layout_marginBottom="4dp"
        android:background="@drawable/btn_style"
        android:fontFamily="@font/bemin"
        android:text="로그인"
        android:textSize="20sp"
        app:layout_constraintBottom_toTopOf="@+id/Join"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent" />

    <androidx.appcompat.widget.AppCompatButton
        android:id="@+id/Join"
        android:layout_width="268dp"
        android:layout_height="49dp"
        android:layout_marginStart="104dp"
        android:layout_marginEnd="104dp"
        android:layout_marginBottom="128dp"
        android:background="@drawable/btn_style2"
        android:fontFamily="@font/bemin"
        android:text="회원가입"
        android:textSize="20sp"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent" />

    <TextView
        android:id="@+id/text1"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginStart="177dp"
        android:layout_marginTop="12dp"
        android:layout_marginEnd="176dp"
        android:fontFamily="@font/bemin"
        android:text="아이디 / 비밀번호 찾기"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.511"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/Join" />
</androidx.constraintlayout.widget.ConstraintLayout>
```
</details>

### 📕 Image
<details>
<summary>제작 이미지</summary> 
<p align="center">
  <img src="https://github.com/Puest/Pleme/assets/127130407/1e339e33-848d-4829-86f8-3553988134ba">
</p>
</details>

---
### 📗 회원가입
- 회원가입 시 Firebase의 데이터가 등록된 경우 동일 계정 가입을 확인 후 에러 메시지를 발생
- Firebase의 처음 등록되어 회원 가입 할 경우 로그인 페이지로 이동

### 📘 Code
<details>
<summary>MainActivity3.kt</summary> 

```
class MainActivity3 : AppCompatActivity() {
    private lateinit var binding: ActivityMainBinding

    //nullable한 FirebaseAuth 객체 선언
    var auth : FirebaseAuth? = null
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main3)
        //auth 객체 초기화
        auth = FirebaseAuth.getInstance()
        //join_btn 뷰 바인딩
        val joinBtn : Button = findViewById(R.id.join_btn)
        joinBtn.setOnClickListener {
            signinAndSignup()
        }

        var relogin: OutlineTextView = findViewById(R.id.relogin)
        relogin.setOnClickListener {
            var intent = Intent(this,MainActivity2::class.java)
            startActivity(intent)
        }
    }

    //signUp(회원가입) 함수
    fun signinAndSignup() {
        var joinID : TextView = findViewById(R.id.join_id)
        var joinPW : TextView = findViewById(R.id.join_pw)

        auth?.createUserWithEmailAndPassword(joinID.text.toString(),joinPW.text.toString())
            ?.addOnCompleteListener {   //통신 완료가 된 후 무슨일을 할지
                    task ->
                if(task.isSuccessful){
                    //회원가입(성공적으로 가입 완료 시)
                    moveMainPage(task.result.user)
                } else if(task.exception?.message.isNullOrEmpty()) {
                    //에러 메세지 출력 - 로그인 실패(틀릴시)
                    Toast.makeText(this,task.exception?.message, Toast.LENGTH_LONG).show()
                }else {
                    //여기가 실행되는 경우는 이미 db에 해당 이메일과 패스워드가 있는 경우
                    //그래서 계정 생성이 아닌 로그인 함수로 이동
                    Toast.makeText(this,task.exception?.message, Toast.LENGTH_LONG).show()
                }
            }
    }

    //성공적 가입 시 이동 페이지
    fun moveMainPage(user:FirebaseUser?){
        if(user != null){
            startActivity(Intent(this,MainActivity2::class.java))
        }
    }
}
```
</details>

<details>
<summary>activity_main3.xml</summary> 

```
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="@drawable/wallpaper"
    tools:context=".MainActivity3">

    <TextView
        android:id="@+id/title_1"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="72dp"
        android:layout_marginBottom="44dp"
        android:fontFamily="@font/bemin"
        android:text="회원가입"
        android:textColor="@color/white"

        android:textSize="60sp"
        app:layout_constraintBottom_toTopOf="@+id/logLayout"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.497"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintVertical_bias="0.317" />

    <com.google.android.material.textfield.TextInputLayout
        android:id="@+id/logLayout"
        style="@style/Widget.MaterialComponents.TextInputLayout.OutlinedBox"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginBottom="70dp"
        app:endIconMode="clear_text"
        app:layout_constraintBottom_toTopOf="@+id/pwLayout"        
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent">

        <EditText
            android:id="@+id/join_id"
            android:layout_width="288dp"
            android:layout_height="74dp"
            android:ems="10"
            android:fontFamily="@font/bemin"
            android:hint="이메일"
            android:inputType="textPersonName"
            android:paddingLeft="10dp"
            tools:layout_editor_absoluteX="62dp"
            tools:layout_editor_absoluteY="224dp" />
    </com.google.android.material.textfield.TextInputLayout>

    <com.google.android.material.textfield.TextInputLayout
        android:id="@+id/pwLayout"        
        style="@style/Widget.MaterialComponents.TextInputLayout.OutlinedBox"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginBottom="80dp"
        app:passwordToggleEnabled="true"
        app:layout_constraintBottom_toTopOf="@+id/join_btn"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent">

        <EditText
            android:id="@+id/join_pw"
            android:layout_width="288dp"
            android:layout_height="74dp"
            android:ems="10"
            android:fontFamily="sans-serif-black"
            android:hint="비밀번호"
            android:inputType="textPassword"
            android:paddingLeft="10dp" />
    </com.google.android.material.textfield.TextInputLayout>

    <androidx.appcompat.widget.AppCompatButton
        android:id="@+id/join_btn"
        android:layout_width="283dp"
        android:layout_height="48dp"
        android:layout_marginBottom="124dp"
        android:background="@drawable/btn_style2"
        android:fontFamily="@font/bemin"
        android:text="회원가입"
        android:textStyle="bold"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent" />

    <TextView
        android:id="@+id/textView"
        android:layout_width="wrap_content"
        android:layout_height="18dp"
        android:layout_marginEnd="148dp"
        android:fontFamily="@font/bemin"
        android:text="이미 가입된 계정이 있습니까?"
        android:textColor="@color/white"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/join_btn"
        app:layout_constraintVertical_bias="0.126" />

    <!-- 로그인하기 텍스트(텍스트 뷰 대신 외곽을 위해 사용자 정의 뷰 제작)-->
    <com.me.pleme.OutlineTextView
        android:id="@+id/relogin"
        android:layout_width="81dp"
        android:layout_height="17dp"
        android:layout_marginTop="13dp"
        android:layout_marginEnd="64dp"
        android:clickable="true"
        android:fontFamily="@font/bemin_1ttf"
        android:text="로그인하기"
        android:textColor="@color/white"
        android:textSize="16sp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/join_btn"
        app:textStroke="true"
        app:textStrokeColor="@color/black"
        app:textStrokeWidth="5" />
</androidx.constraintlayout.widget.ConstraintLayout>
```
</details>

### 📕 Image
<details>
<summary>제작 이미지</summary> 
<p align="center">
  <img src="https://github.com/Puest/Pleme/assets/127130407/31cdcb7d-8efb-46eb-8248-31fc34fc6b32">
</p>
</details>
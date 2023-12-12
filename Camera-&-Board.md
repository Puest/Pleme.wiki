# 🏷️ Camera & Board
###  📗 카메라
- 사진을 가져올 앨범의 위치를 명시하여 갤러리에 연동
- 사진 선택 후 Upload 버튼을 클릭 시, 선택한 이미지가 Firebase 스토리지에 업로드
- 선택된 이미지와 함께 가벼운 캡션을 적어서 이미지의 대한 설명도 업로드
### 📘 Code
<details>
<summary>AddPhotoActivity.kt</summary>

```
@Suppress("DEPRECATION")
class AddPhotoActivity : AppCompatActivity() {
    var PICK_IMAGE_FROM_ALBUM = 0
    var storage : FirebaseStorage? = null
    var photoUri : Uri? = null
    var auth : FirebaseAuth? = null
    var firestore : FirebaseFirestore? = null
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.fragment_photo)

        // 스토리지, auih, firestore 초기화
        storage = FirebaseStorage.getInstance()
        auth = FirebaseAuth.getInstance()
        firestore = FirebaseFirestore.getInstance()

        // 앨범 열기
        var photoPickerIntent = Intent(Intent.ACTION_PICK)
        photoPickerIntent.type = "image/*"
        startActivityForResult(photoPickerIntent,PICK_IMAGE_FROM_ALBUM)

        //버튼 이벤트(업로드)
        val addphoto_btn_upload : Button = findViewById(R.id.addphoto_btn_upload)
        addphoto_btn_upload.setOnClickListener {
            contentUpload()
        }
    }


    override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
        super.onActivityResult(requestCode, resultCode, data)
        if(requestCode == PICK_IMAGE_FROM_ALBUM){
            if (resultCode == Activity.RESULT_OK){
                //사진 선택 시 경로 이쪽으로 이동
                photoUri = data?.data
                val addphoto_image : ImageView = findViewById(R.id.addphoto_image)
                addphoto_image.setImageURI(photoUri)

            }else{
                //취소 버튼
                finish()
            }
        }
    }

    fun contentUpload() {
        //파일 이름
        var timestamp = SimpleDateFormat("yyyyMMdd_HHmmss").format(Date())
        var imageFileName = "IMAGE_" + timestamp + "_.png"

        //Promise method --> 구글 권장 방식
        var storageRef = storage?.reference?.child("images")?.child(imageFileName)

        //이미지 업로드(promise 방식)
        storageRef?.putFile(photoUri!!)?.continueWithTask { task: Task<UploadTask.TaskSnapshot> ->
            return@continueWithTask storageRef.downloadUrl
        }?.addOnSuccessListener { uri ->
            var contentDTO = ContentDTO()

            //ContentDTO 데이터 클래스 생성.(image의 downloadUrl 저장)
            contentDTO.imageUrl = uri.toString()
            //currentUser의 uid 저장
            contentDTO.uid = auth?.currentUser?.uid
            //currentUser의 email(userId) 저장
            contentDTO.userId = auth?.currentUser?.email

            val addphoto_edit_explain: EditText = findViewById(R.id.addphoto_edit_explain)
            contentDTO.explain = addphoto_edit_explain.text.toString()

            contentDTO.timestamp = System.currentTimeMillis()

            firestore?.collection("images")?.document()?.set(contentDTO)

            setResult(Activity.RESULT_OK)
            finish()
        }
    }
}
```
</details>
<details>
<summary>fragment_photo.xml</summary>

```
<RelativeLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".navigation.AddPhotoActivity">

    <!-- Toolbar -->
    <androidx.appcompat.widget.Toolbar
        android:id="@+id/my_toolbar"
        android:background="#AFD9FE"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_alignParentTop="true">

        <RelativeLayout
            android:id="@+id/constraintLayout"
            android:layout_width="match_parent"
            android:layout_height="80dp">

            <ImageView
                android:id="@+id/icon_1"
                android:layout_width="78dp"
                android:layout_height="match_parent"
                android:src="@drawable/pic" />

            <ImageView
                android:id="@+id/icon_2"
                android:layout_width="128dp"
                android:layout_height="match_parent"
                android:layout_marginStart="70dp"
                android:src="@drawable/leme" />
        </RelativeLayout>
    </androidx.appcompat.widget.Toolbar>
    <LinearLayout
        android:id="@+id/toolbar_division"
        android:layout_below="@+id/my_toolbar"
        android:orientation="horizontal"
        android:layout_width="match_parent"
        android:layout_height="1dp"></LinearLayout>

    <ImageView
        android:id="@+id/addphoto_image"
        android:layout_width="100dp"
        android:layout_height="100dp"
        android:layout_below="@+id/toolbar_division"
        android:layout_marginStart="8dp"
        android:layout_marginTop="8dp"
        android:layout_marginEnd="8dp"
        android:layout_marginBottom="8dp" />
    <com.google.android.material.textfield.TextInputLayout
        android:id="@+id/editText"
        android:layout_below="@+id/toolbar_division"
        android:layout_toRightOf="@+id/addphoto_image"
        android:layout_width="match_parent"
        android:layout_height="wrap_content">
        <EditText
            android:gravity="top"
            android:id="@+id/addphoto_edit_explain"
            android:hint="Image description"
            android:layout_width="match_parent"
            android:layout_height="100dp"/>
    </com.google.android.material.textfield.TextInputLayout>
    <Button
        android:id="@+id/addphoto_btn_upload"
        android:text="Photo Upload"
        android:layout_toRightOf="@+id/addphoto_image"
        android:layout_below="@+id/editText"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"/>

</RelativeLayout>
```
</details>

### 📕 Image
<details>
<summary>제작 이미지</summary> 
<p align="center">
  <img src="https://github.com/Puest/Pleme/assets/127130407/b5c2c7f3-1c3e-4e53-b5c1-84c33fb677f7">
</p>
</details>

---

###  📗 게시판
- Firebase의 컬렉션에 저장된 데이터를 가져와 TimeStamp 순으로 정렬되어 표시
- 새로운 Data가 도착할 때마다 리스트가 갱신되면서 스크롤을 통해 게시물 확인 가능
- 상대방의 글에 공감을 표현하기 위한 왕관 버튼 기능으로 favoriteCount를 지정하여 UID에 따라 한번 값을 증가 감소 가능
- 댓글을 작성한 사용자의 정보를 얻기 위해서 서버에서 넘어온 userId와 comment를 매핑해 UID에 일치하는 값을 가져와 댓글과 함께 보여줌

### 📘 Code
<details>
<summary>BoardFragment.kt</summary>

```
class BoardFragment : Fragment() {

    var firestore : FirebaseFirestore? = null
    var uid : String? = null
    override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?): View? {
        //프레그먼트 레이아웃 받아오는 부분
        var view = LayoutInflater.from(activity).inflate(R.layout.fragment_board, container, false)
        firestore = FirebaseFirestore.getInstance()
        uid = FirebaseAuth.getInstance().currentUser?.uid

        val recyclerView = view.findViewById<RecyclerView>(R.id.detailviewfragment_recyclerview)
        recyclerView.adapter = DetailViewRecyclerViewAdapter()
        recyclerView.layoutManager = LinearLayoutManager(activity)

        return view
    }

    //디테일뷰의 아이템과 디테일뷰 layout을 합치는 어뎁터
    inner class DetailViewRecyclerViewAdapter : RecyclerView.Adapter<RecyclerView.ViewHolder>(){
        var contentDTOs : ArrayList<ContentDTO> = arrayListOf()
        var contentUidList : ArrayList<String> = arrayListOf()

        //시간순으로 이미지들을 받아오고 만약 연결된 주소의 데이터가 바뀌면 바때마다 자동으로 업데이트해줌
        init {
            firestore?.collection("images")?.orderBy("timestamp")?.addSnapshotListener { querySnapshot, firebaseFirestoreException ->
                contentDTOs.clear()
                contentUidList.clear()
                if(querySnapshot == null) return@addSnapshotListener

                for (snapshot in querySnapshot!!.documents) {
                    var item = snapshot.toObject(ContentDTO::class.java)
                    contentDTOs.add(item!!)
                    contentUidList.add(snapshot.id)
                }
                notifyDataSetChanged()      //값 새로고침 자동으로!
            }
        }

        //화면을 최초 로딩하여 만들어진 View가 없는 경우, xml파일을 inflate하여 ViewHolder를 생성한다.
        override fun onCreateViewHolder(p0: ViewGroup, p1: Int): RecyclerView.ViewHolder {
            var view = LayoutInflater.from(p0.context).inflate(R.layout.item_detail,p0,false)
            return CustomViewHolder(view)
        }

        //클래스를 만들어서 리턴해주는이유는 메모리사용량 딱히 사용하지 않아도 문제 X.
        inner class CustomViewHolder(view: View) : RecyclerView.ViewHolder(view)

        //위의 onCreateViewHolder에서 만든 view와 실제 입력되는 각각의 데이터를 연결
        //서버에서 넘어온 데이터들을 연결!
        override fun getItemCount(): Int {
            return contentDTOs.size
        }

        override fun onBindViewHolder(p0: RecyclerView.ViewHolder, p1: Int) {
            var viewholder = (p0 as CustomViewHolder).itemView

            //uesrId
            viewholder.findViewById<TextView>(R.id.detailviewitem_profile_textView).text = contentDTOs!![p1].userId

            //Image
            Glide.with(p0.itemView.context).load(contentDTOs!![p1].imageUrl).into(viewholder.findViewById(R.id.detailviewitem_imageview_content))

            //Explain of content
            viewholder.findViewById<TextView>(R.id.detailviewitem_explain_textview).text = contentDTOs!![p1].explain

            //likes
            viewholder.findViewById<TextView>(R.id.detailviewitem_favoritecounter_textview).text = "Likes " + contentDTOs!![p1].favoriteCount + "개"

            //좋아요 이벤트
            viewholder.findViewById<ImageView>(R.id.detailviewitem_favorite_imageview).setOnClickListener{
                favoriteEvent(p1)
            }
            FirebaseFirestore.getInstance().collection("profileImages").document(contentDTOs[p1].uid!!).get().addOnCompleteListener{ task ->
                if(task.isSuccessful){
                    val url = task.result!!["image"]
                    Glide.with(viewholder.context).load(url).apply(RequestOptions().circleCrop()).into(viewholder.findViewById(R.id.detailviewitem_profile_image))
                }
            }

            //좋아요 카운터 하트색상 이벤트
            if(contentDTOs!![p1].favorites.containsKey(uid)){
                //좋아요 클릭시(누른상태)
                viewholder.findViewById<ImageView>(R.id.detailviewitem_favorite_imageview).setImageResource(R.drawable.ic_favorite)
            } else {
                //좋아요 클릭시(안누른상태)
                viewholder.findViewById<ImageView>(R.id.detailviewitem_favorite_imageview).setImageResource(R.drawable.ic_favorite_border)
            }

            viewholder.findViewById<ImageView>(R.id.detailviewitem_profile_image).setOnClickListener {
                var fragment = UserFragment()
                var bundle = Bundle()
                bundle.putString("destinationUid",contentDTOs[p1].uid)
                bundle.putString("userId",contentDTOs[p1].userId)
                fragment.arguments = bundle
                activity?.supportFragmentManager?.beginTransaction()?.replace(R.id.main_content,fragment)?.commit()

            }
            viewholder.findViewById<ImageView>(R.id.detailviewitem_comment_imageview).setOnClickListener {v ->
                var intent = Intent(v.context,CommentActivity::class.java)
                intent.putExtra("contentUid",contentUidList[p1])
                intent.putExtra("destinationUid",contentDTOs[p1].uid)
                startActivity(intent)

            }
        }
        fun favoriteEvent(position : Int){
            var tsDoc = firestore?.collection("images")?.document(contentUidList[position])
            firestore?.runTransaction{ transaction ->

                var contentDTO = transaction.get(tsDoc!!).toObject(ContentDTO::class.java)

                if(contentDTO!!.favorites.containsKey(uid)) {
                    //좋아요 클릭이 되어있을 경우
                    contentDTO.favoriteCount = contentDTO?.favoriteCount!! - 1
                    contentDTO.favorites.remove(uid)
                } else {
                    //좋아요 클릭이 안 되어있을 경우
                    contentDTO.favoriteCount = contentDTO?.favoriteCount!! + 1
                    contentDTO.favorites[uid!!] = true
                    favoriteAlarm(contentDTOs[position].uid!!)
                }
                transaction.set(tsDoc, contentDTO)
            }
        }

        fun favoriteAlarm(destinationUid : String){
            var alarmDTO = AlarmDTO()
            alarmDTO.destinationUid = destinationUid
            alarmDTO.userId = FirebaseAuth.getInstance().currentUser?.email
            alarmDTO.uid = FirebaseAuth.getInstance().currentUser?.uid
            alarmDTO.kind = 0
            alarmDTO.timestamp = System.currentTimeMillis()
            FirebaseFirestore.getInstance().collection("alarms").document().set(alarmDTO)

            var message = FirebaseAuth.getInstance()?.currentUser?.email + getString(R.string.alarm_favorite)
            FcmPush.instance.sendMessage(destinationUid, "Pleme", message)
        }

        fun favoriteAlarm2(destinationUid : String){
            var alarmDTO = AlarmDTO()
            alarmDTO.destinationUid = destinationUid
            alarmDTO.userId = FirebaseAuth.getInstance().currentUser?.email
            alarmDTO.uid = FirebaseAuth.getInstance().currentUser?.uid
            alarmDTO.kind = 3
            alarmDTO.timestamp = System.currentTimeMillis()
            FirebaseFirestore.getInstance().collection("alarms").document().set(alarmDTO)

            var message = FirebaseAuth.getInstance()?.currentUser?.email + getString(R.string.alarm_poke)
            FcmPush.instance.sendMessage(destinationUid, "Pleme", message)
        }


    }
}
```
</details>

<details>
<summary>AddPhotoActivity.kt</summary>

```
class CommentActivity : AppCompatActivity() {
    var contentUid : String? = null
    var destinationUid : String? = null
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_comment)
        contentUid = intent.getStringExtra("contentUid")
        destinationUid = intent.getStringExtra("destinationUid")

        val comment_recyclerview : RecyclerView = findViewById(R.id.comment_recyclerview)
        comment_recyclerview.adapter = CommentRecyclerviewAdapter()
        comment_recyclerview.layoutManager = LinearLayoutManager(this)

        val comment_btn_send : Button = findViewById(R.id.comment_btn_send)
        val comment_edit_message : EditText = findViewById(R.id.comment_edit_message)


        comment_btn_send?.setOnClickListener{
            var comment = ContentDTO.Comment()
            comment.userId = FirebaseAuth.getInstance().currentUser?.email
            comment.uid = FirebaseAuth.getInstance().currentUser?.uid
            comment.comment = comment_edit_message.text.toString()
            comment.timestamp = System.currentTimeMillis()

            FirebaseFirestore.getInstance().collection("images").document(contentUid!!).collection("comments").document().set(comment)
            commentAlarm(destinationUid!!, comment_edit_message.text.toString())
            comment_edit_message.setText("")
        }
    }

    fun commentAlarm(destinationUid : String, message: String){
        var alarmDTO = AlarmDTO()
        alarmDTO.destinationUid = destinationUid
        alarmDTO.userId = FirebaseAuth.getInstance().currentUser?.email
        alarmDTO.kind = 1
        alarmDTO.uid = FirebaseAuth.getInstance().currentUser?.uid
        alarmDTO.timestamp = System.currentTimeMillis()
        alarmDTO.message = message
        FirebaseFirestore.getInstance().collection("alarms").document().set(alarmDTO)

        var msg = FirebaseAuth.getInstance()?.currentUser?.email + getString(R.string.alarm_comment) + " of " + message
        FcmPush.instance.sendMessage(destinationUid, "Pleme", msg)
    }

    inner class CommentRecyclerviewAdapter : RecyclerView.Adapter<RecyclerView.ViewHolder>() {
        var comments : ArrayList<ContentDTO.Comment> = arrayListOf()

        //게시글 순서(Timestamp 순)
        init{
            FirebaseFirestore.getInstance()
                .collection("images")
                .document(contentUid!!)
                .collection("comments")
                .orderBy("timestamp")
                .addSnapshotListener { querySnapshot, firebaseFirestoreException ->
                    comments.clear()
                    if(querySnapshot == null) return@addSnapshotListener

                    for(snapshot in querySnapshot.documents!!){
                        comments.add(snapshot.toObject(ContentDTO.Comment::class.java)!!)
                    }
                    notifyDataSetChanged()
                }
        }

        //RecycleView 메모리 절약(CustomViewHolder 사용)
        override fun onCreateViewHolder(p0: ViewGroup, p1: Int): RecyclerView.ViewHolder {
            var view = LayoutInflater.from(p0.context).inflate(R.layout.item_comment,p0,false)
            return CustomViewHolder(view)
        }
        private inner class CustomViewHolder(view: View): RecyclerView.ViewHolder(view)

        //DB 개수
        override fun getItemCount(): Int {
            return comments.size
        }

        override fun onBindViewHolder(p0: RecyclerView.ViewHolder, p1: Int) {
            var view = p0.itemView
            view.findViewById<TextView>(R.id.commentviewitem_textview_comment).text = comments[p1].comment
            view.findViewById<TextView>(R.id.commentviewitem_textview_profile).text = comments[p1].userId

            FirebaseFirestore.getInstance()
                .collection("profileImages")
                .document(comments[p1].uid!!)
                .get()
                .addOnCompleteListener { task ->
                    if(task.isSuccessful){
                        var url = task.result!!["image"]
                        Glide.with(p0.itemView.context).load(url).apply(RequestOptions().circleCrop()).into(view.findViewById<ImageView>(R.id.commentviewitem_imageview_profile))
                    }
                }
        }
    }
}
```
</details>
<details>
<summary>item_detail.xml</summary>

```
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_marginBottom="40dp"
    android:orientation="vertical">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="50dp"
        android:background="#E6D1AD"
        android:gravity="center_vertical">

        <ImageView
            android:id="@+id/detailviewitem_profile_image"
            android:layout_width="35dp"
            android:layout_height="35dp"
            android:layout_margin="7.5dp"
            android:src="@mipmap/ic_launcher" />

        <TextView
            android:id="@+id/detailviewitem_profile_textView"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content" />
    </LinearLayout>

    <ImageView
        android:id="@+id/detailviewitem_imageview_content"
        android:layout_width="match_parent"
        android:layout_height="250dp"
        android:scaleType="fitXY" />

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="50dp"

        android:background="#E6D1AD"
        android:gravity="center_vertical">

        <ImageView
            android:id="@+id/detailviewitem_favorite_imageview"
            android:layout_width="35dp"
            android:layout_height="35dp"
            android:layout_marginLeft="8dp"
            android:src="@drawable/ic_favorite_border" />

        <ImageView
            android:id="@+id/detailviewitem_comment_imageview"
            android:layout_width="35dp"
            android:layout_height="35dp"
            android:layout_marginLeft="5dp"
            android:src="@drawable/ic_chat_black" />
    </LinearLayout>

    <TextView
        android:id="@+id/detailviewitem_favoritecounter_textview"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginLeft="5dp"
        android:text="좋아요 0개" />

    <TextView
        android:id="@+id/detailviewitem_explain_textview"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginLeft="5dp"
        android:layout_marginRight="8dp"
        android:text="Explain content" />
</LinearLayout>
```
</details>

<details>
<summary>activity_comment.xml</summary>

```
<RelativeLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".navigation.CommentActivity">
    <androidx.appcompat.widget.Toolbar
        android:id="@+id/my_toolbar"
        android:background="#AFD9FE"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_alignParentTop="true">
        <RelativeLayout
            android:id="@+id/constraintLayout"
            android:layout_width="match_parent"
            android:layout_height="80dp">

            <ImageView
                android:id="@+id/icon_1"
                android:layout_width="78dp"
                android:layout_height="match_parent"
                android:src="@drawable/pic" />

            <ImageView
                android:id="@+id/icon_2"
                android:layout_width="128dp"
                android:layout_height="match_parent"
                android:layout_marginStart="70dp"
                android:src="@drawable/leme" />
        </RelativeLayout>
    </androidx.appcompat.widget.Toolbar>
    <LinearLayout
        android:orientation="horizontal"
        android:id="@+id/toolbar_division"
        android:layout_below="@+id/my_toolbar"
        android:background="@color/colorDivision"
        android:layout_width="match_parent"
        android:layout_height="1dp"></LinearLayout>
    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/comment_recyclerview"
        android:layout_marginTop="8dp"
        android:layout_marginBottom="30dp"
        android:layout_below="@+id/toolbar_division"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"></androidx.recyclerview.widget.RecyclerView>
    <Button
        android:id="@+id/comment_btn_send"
        android:layout_alignParentRight="true"
        android:layout_below="@+id/comment_recyclerview"
        android:layout_margin="10dp"
        android:text="@string/send"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"/>
    <EditText
        android:id="@+id/comment_edit_message"
        android:layout_toLeftOf="@+id/comment_btn_send"
        android:layout_below="@+id/comment_recyclerview"
        android:layout_margin="10dp"
        android:enabled="true"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"/>
</RelativeLayout>
```
</details>

### 📕 Image
<details>
<summary>제작 이미지</summary> 
<p align="center">
  <img src="https://github.com/Puest/Pleme/assets/127130407/446c0a07-9e18-47ee-aa84-2b6df3e60d38">
</p>
</details>
# 🏷️ User & Alarm
###  📗 사용자(나, 상대방)
- 게시판에서 올린 글을 확인하는 기능으로, 특히 게시물을 올린 사용자를 식별하기 위한 역할
- 사용자(나): 업로드한 게시물을 정사각형 이미지View를 통해 페이지의 맞는 이미지 개수가 저장
- 사용자(나): uid와 현재 로그인 된 사용자 값이 같은 경우 로그아웃 버튼이 생성
- 사용자(상대방): 게시판을 통해 상대방이 올린 게시글의 이름을 클릭할 경우 uid를 저장된 Database에서 판별하여 상대방의 사용자 페이지가 열림
- 사용자(상대방): uid와 현재 로그인 된 사용자 값이 다른 경우 상대방 페이지가 뜨면서 Follow 가능
### 📘 Code
<details>
<summary>UserFragment.kt</summary>

```
class UserFragment : Fragment() {
    var fragmentView: View? = null
    var firestore: FirebaseFirestore? = null
    var uid: String? = null
    var auth: FirebaseAuth? = null
    var currentUserUid: String? = null

    companion object {
        var PICK_PROFILE_FROM_ALBUM = 10
    }

    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View? {

        fragmentView =
            LayoutInflater.from(activity).inflate(R.layout.fragment_user, container, false)
        uid = arguments?.getString("destinationUid")
        firestore = FirebaseFirestore.getInstance()
        auth = FirebaseAuth.getInstance()
        currentUserUid = auth?.currentUser?.uid

        if (uid == currentUserUid) {
            //내 페이지
            fragmentView?.findViewById<Button>(R.id.account_btn_follow_signout)?.text =
                getString(R.string.signout)
            fragmentView?.findViewById<Button>(R.id.account_btn_follow_signout)
                ?.setOnClickListener {
                    activity?.finish()
                    startActivity(Intent(activity, MainActivity2::class.java))
                    auth?.signOut()
                }
        } else {
            //상대창 페이지
            fragmentView?.findViewById<Button>(R.id.account_btn_follow_signout)?.text =
                getString(R.string.follow)
            var mainactivity = (activity as Main_page1)
            mainactivity?.findViewById<TextView>(R.id.toolbar_username)?.text =
                arguments?.getString("userId")
            mainactivity?.findViewById<ImageView>(R.id.toolbar_btn_back)?.setOnClickListener {
                mainactivity.findViewById<BottomNavigationView>(R.id.bottom_navigation)?.selectedItemId =
                    R.id.action_home
            }
            mainactivity?.findViewById<ImageView>(R.id.icon_1)?.visibility = View.GONE
            mainactivity?.findViewById<ImageView>(R.id.icon_2)?.visibility = View.GONE
            mainactivity?.findViewById<TextView>(R.id.toolbar_username)?.visibility = View.VISIBLE
            mainactivity?.findViewById<ImageView>(R.id.toolbar_btn_back)?.visibility = View.VISIBLE
            fragmentView?.findViewById<Button>(R.id.account_btn_follow_signout)
                ?.setOnClickListener {
                    requestFollow()
                }
        }
        fragmentView?.findViewById<RecyclerView>(R.id.account_recyclerview)?.adapter =
            UserFragmentRecyclerViewAdapter()
        fragmentView?.findViewById<RecyclerView>(R.id.account_recyclerview)?.layoutManager =
            GridLayoutManager(requireActivity(), 3)

        fragmentView?.findViewById<ImageView>(R.id.account_iv_profile)?.setOnClickListener {
            var photoPickerIntent = Intent(Intent.ACTION_PICK)
            photoPickerIntent.type = "image/*"
            activity?.startActivityForResult(photoPickerIntent, PICK_PROFILE_FROM_ALBUM)
        }
        getProfileImage()
        getFollowerAndFollowing()
        return fragmentView
    }

    fun getFollowerAndFollowing() {
        firestore?.collection("users")?.document(uid!!)
            ?.addSnapshotListener { documentSnapshot, firebaseFirestoreException ->
                if (documentSnapshot == null) return@addSnapshotListener
                var followDTO = documentSnapshot.toObject(FollowDTO::class.java)
                if (followDTO?.followingCount != null) {
                    fragmentView?.findViewById<TextView>(R.id.account_tv_following_count)?.text =
                        followDTO.followingCount?.toString()
                }
                if (followDTO?.followerCount != null) {
                    fragmentView?.findViewById<TextView>(R.id.account_tv_follower_count)?.text =
                        followDTO.followerCount?.toString()
                    if (followDTO?.followers?.containsKey(currentUserUid!!) == true) {
                        fragmentView?.findViewById<Button>(R.id.account_btn_follow_signout)?.text =
                            getString(R.string.follow_cancel)
                        fragmentView?.findViewById<Button>(R.id.account_btn_follow_signout)?.background?.setColorFilter(
                            ContextCompat.getColor(requireActivity()!!, R.color.colorLightGray),
                            PorterDuff.Mode.MULTIPLY
                        )
                    } else {
                        if (uid != currentUserUid) {
                            fragmentView?.findViewById<Button>(R.id.account_btn_follow_signout)?.text =
                                getString(R.string.follow)
                            fragmentView?.findViewById<Button>(R.id.account_btn_follow_signout)?.background?.colorFilter =
                                null
                        }
                    }
                }
            }
    }

    fun requestFollow() {
        var tsDocFollowing = firestore?.collection("users")?.document(currentUserUid!!)
        firestore?.runTransaction { transaction ->
            var followDTO = transaction.get(tsDocFollowing!!).toObject(FollowDTO::class.java)
            if (followDTO == null) {
                followDTO = FollowDTO()
                followDTO!!.followingCount = 1
                followDTO!!.followers[uid!!] = true

                transaction.set(tsDocFollowing, followDTO)
                return@runTransaction
            }
            if (followDTO.followings.containsKey(uid)) {
                //이미 팔로잉시 (취소)
                followDTO?.followingCount = followDTO.followingCount - 1
                followDTO?.followings?.remove(uid)
            } else {
                //팔로잉
                followDTO?.followingCount = followDTO.followingCount + 1
                followDTO.followings[uid!!] = true
            }
            transaction.set(tsDocFollowing, followDTO)
            return@runTransaction
        }
        //내가 팔로잉 한 상대방 계정에 접근 코드
        var tsDocFollower = firestore?.collection("users")?.document(uid!!)
        firestore?.runTransaction { transaction ->
            var followDTO = transaction.get(tsDocFollower!!).toObject(FollowDTO::class.java)
            if (followDTO == null) {
                followDTO = FollowDTO()
                followDTO!!.followerCount = 1
                followDTO!!.followers[currentUserUid!!] = true
                followerAlarm(uid!!)
                transaction.set(tsDocFollower, followDTO!!)
                return@runTransaction
            }
            if (followDTO!!.followers.containsKey(currentUserUid)) {
                //이미 팔로잉시 (취소)
                followDTO!!.followerCount = followDTO!!.followerCount - 1
                followDTO!!.followers.remove(currentUserUid!!)
            } else {
                //팔로잉
                followDTO!!.followerCount = followDTO!!.followerCount + 1
                followDTO!!.followers[currentUserUid!!] = true
                followerAlarm(uid!!)
            }
            transaction.set(tsDocFollower, followDTO!!)
            return@runTransaction
        }
    }

    fun followerAlarm(destinationUid: String) {
        var alarmDTO = AlarmDTO()
        alarmDTO.destinationUid = destinationUid
        alarmDTO.userId = auth?.currentUser?.email
        alarmDTO.uid = auth?.currentUser?.uid
        alarmDTO.kind = 2
        alarmDTO.timestamp = System.currentTimeMillis()
        FirebaseFirestore.getInstance().collection("alarms").document().set(alarmDTO)

        var message = auth?.currentUser?.email + getString(R.string.alarm_follow)
        FcmPush.instance.sendMessage(destinationUid, "Pleme", message)
    }

    fun getProfileImage() {
        firestore?.collection("profileImages")?.document(uid!!)
            ?.addSnapshotListener { documentSnapshot, firebaseFirestoreException ->
                if (documentSnapshot == null) return@addSnapshotListener
                if (documentSnapshot.data != null) {
                    var url = documentSnapshot?.data!!["image"]
                    Glide.with(requireActivity()!!).load(url).apply(RequestOptions().circleCrop())
                        .into(fragmentView?.findViewById<ImageView>(R.id.account_iv_profile)!!)
                }
            }
    }

    inner class UserFragmentRecyclerViewAdapter : RecyclerView.Adapter<RecyclerView.ViewHolder>() {
        var contentDTOs: ArrayList<ContentDTO> = arrayListOf()

        init {
            firestore?.collection("images")?.whereEqualTo("uid", uid)
                ?.addSnapshotListener { querySnapshot, firebaseFirestoreException ->
                    //Somtimes, This cod return null of querySnapshot when it signout
                    if (querySnapshot == null) return@addSnapshotListener

                    //Get data
                    for (snapshot in querySnapshot.documents) {
                        contentDTOs.add(snapshot.toObject(ContentDTO::class.java)!!)
                    }

                    fragmentView?.findViewById<TextView>(R.id.account_tv_post_count)?.text =
                        contentDTOs.size.toString()

                    notifyDataSetChanged()
                }
        }

        override fun onCreateViewHolder(p0: ViewGroup, p1: Int): RecyclerView.ViewHolder {
            var width = resources.displayMetrics.widthPixels / 3

            var imageview = ImageView(p0.context)
            imageview.layoutParams = LinearLayoutCompat.LayoutParams(width, width)
            return CustomViewHolder(imageview)
        }

        inner class CustomViewHolder(var imageview: ImageView) :
            RecyclerView.ViewHolder(imageview) {

        }

        override fun getItemCount(): Int {
            return contentDTOs.size
        }

        override fun onBindViewHolder(p0: RecyclerView.ViewHolder, p1: Int) {
            var imageview = (p0 as CustomViewHolder).imageview
            Glide.with(p0.itemView.context).load(contentDTOs[p1].imageUrl)
                .apply(RequestOptions().centerCrop()).into(imageview)
        }

    }
}
```
</details>
<details>
<summary>fragment.xml</summary>

```
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="match_parent"
    android:layout_height="match_parent">
    <RelativeLayout
        android:layout_width="match_parent"
        android:layout_height="100dp">
        <ImageView
            android:id="@+id/account_iv_profile"
            android:src="@drawable/ic_account"
            android:layout_alignParentLeft="true"
            android:layout_width="100dp"
            android:layout_height="100dp"/>
        <androidx.appcompat.widget.AppCompatButton
            android:id="@+id/account_btn_follow_signout"
            android:text="@string/follow"
            android:layout_toRightOf="@+id/account_iv_profile"
            android:background="@drawable/btn_style"
            android:layout_alignParentBottom="true"
            android:layout_width="match_parent"
            android:layout_height="40dp"/>
        <LinearLayout
            android:gravity="center"
            android:layout_toRightOf="@+id/account_iv_profile"
            android:layout_above="@+id/account_btn_follow_signout"
            android:layout_width="match_parent"
            android:layout_height="match_parent">
            <LinearLayout
                android:layout_weight="1"
                android:gravity="center"
                android:orientation="vertical"
                android:layout_width="0dp"
                android:layout_height="wrap_content">
                <TextView
                    android:text="@string/post"
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"/>
                <TextView
                    android:id="@+id/account_tv_post_count"
                    android:text="@string/count_0"
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"/>
            </LinearLayout>

            <LinearLayout
                android:layout_weight="1"
                android:gravity="center"
                android:orientation="vertical"
                android:layout_width="0dp"
                android:layout_height="wrap_content">
                <TextView
                    android:text="@string/follower"
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"/>
                <TextView
                    android:id="@+id/account_tv_follower_count"
                    android:text="@string/count_0"
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"/>
            </LinearLayout>

            <LinearLayout
                android:layout_weight="1"
                android:gravity="center"
                android:orientation="vertical"
                android:layout_width="0dp"
                android:layout_height="wrap_content">
                <TextView
                    android:text="@string/following"
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"/>
                <TextView
                    android:id="@+id/account_tv_following_count"
                    android:text="@string/count_0"
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"/>
            </LinearLayout>
        </LinearLayout>
    </RelativeLayout>
    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/account_recyclerview"
        android:layout_width="match_parent"
        android:layout_height="match_parent">

    </androidx.recyclerview.widget.RecyclerView>
</LinearLayout>

```
</details>

### 📕 Image
<details>
<summary>제작 이미지</summary> 
<p align="center">
  <img src="https://github.com/Puest/Pleme/assets/127130407/1bb9f924-31d7-492f-ab7e-f62959d4730c">
</p>
</details>
<details>
<summary>제작 이미지</summary> 
<p align="center">
  <img src="https://github.com/Puest/Pleme/assets/127130407/72c814f1-c1ef-427e-af7a-7466cd47085a">
</p>
</details>

---

###  📗 알람
- Firebase에 저장된 알람을 사용자에게 표시
- 종류 별 알람 코드를 입력해 알람을 저장하는 리스트에 기능에 따라 메시지를 다르게 표시
(ex. 0: 좋아요 알람, 1: 댓글 알람, 2: 팔로우 알람 4: 콕찌르기 알람, 5: 편지 알람)
- 식별 가능한 알람이 오도록 상대방의 프로필 사진과 message가 같이 보여지도록 설정

### 📘 Code
<details>
<summary>AlarmFragment.kt</summary>

```
class AlarmFragment : Fragment() {

    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View? {
        var view = LayoutInflater.from(activity).inflate(R.layout.fragment_alarm, container, false)
        view.findViewById<RecyclerView>(R.id.alarmfragment_recyclerview).adapter =
            AlarmRecyclerviewAdapter()
        view.findViewById<RecyclerView>(R.id.alarmfragment_recyclerview).layoutManager =
            LinearLayoutManager(activity)
        return view
    }

    inner class AlarmRecyclerviewAdapter : RecyclerView.Adapter<RecyclerView.ViewHolder>() {
        var alarmDTOList: ArrayList<AlarmDTO> = arrayListOf()

        init {
            val uid = FirebaseAuth.getInstance().currentUser?.uid

            FirebaseFirestore.getInstance().collection("alarms").whereEqualTo("destinationUid", uid)
                .addSnapshotListener { querySnapshot, firebaseFirestoreException ->
                    alarmDTOList.clear()
                    if (querySnapshot == null) return@addSnapshotListener

                    for (snapshot in querySnapshot.documents) {
                        alarmDTOList.add(snapshot.toObject(AlarmDTO::class.java)!!)
                    }
                    notifyDataSetChanged()
                }
        }

        override fun onCreateViewHolder(p0: ViewGroup, p1: Int): RecyclerView.ViewHolder {
            var view = LayoutInflater.from(p0.context).inflate(R.layout.item_comment, p0, false)
            return CustomViewHolder(view)
        }

        inner class CustomViewHolder(view: View) : RecyclerView.ViewHolder(view)

        override fun getItemCount(): Int {
            return alarmDTOList.size
        }

        override fun onBindViewHolder(p0: RecyclerView.ViewHolder, p1: Int) {
            var view = p0.itemView

            FirebaseFirestore.getInstance().collection("profileImages")
                .document(alarmDTOList[p1].uid!!).get().addOnCompleteListener { task ->
                if (task.isSuccessful) {
                    val url = task.result!!["image"]
                    Glide.with(view.context).load(url).apply(RequestOptions().circleCrop())
                        .into(view.findViewById(R.id.commentviewitem_imageview_profile))
                }
            }

            when (alarmDTOList[p1].kind) {
                0 -> {
                    var str_0 = alarmDTOList[p1].userId + " " + getString(R.string.alarm_favorite)
                    view.findViewById<TextView>(R.id.commentviewitem_textview_profile).text = str_0
                }

                1 -> {
                    var str_0 =
                        alarmDTOList[p1].userId + " 님이 \"" + alarmDTOList[p1].message + getString(R.string.alarm_comment)
                    view.findViewById<TextView>(R.id.commentviewitem_textview_profile).text = str_0
                }

                2 -> {
                    var str_0 = alarmDTOList[p1].userId + " " + getString(R.string.alarm_follow)
                    view.findViewById<TextView>(R.id.commentviewitem_textview_profile).text = str_0
                }

                3 -> {
                    var str_0 = alarmDTOList[p1].userId + " " + getString(R.string.alarm_poke)
                    view.findViewById<TextView>(R.id.commentviewitem_textview_profile).text = str_0
                }
            }
            view.findViewById<TextView>(R.id.commentviewitem_textview_comment).visibility =
                View.INVISIBLE
        }
    }
}
```
</details>
<details>
<summary>item_comment.xml</summary>

```
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="horizontal"
    android:layout_width="match_parent"
    android:layout_height="55dp">
    <ImageView
        android:id="@+id/commentviewitem_imageview_profile"
        android:layout_margin="7.5dp"
        android:layout_width="35dp"
        android:layout_height="35dp"/>
    <TextView
        android:id="@+id/commentviewitem_textview_profile"
        android:layout_margin="7.5dp"
        android:textStyle="bold"
        android:text="UserID"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"/>

    <TextView
        android:id="@+id/commentviewitem_textview_comment"
        android:layout_margin="7.5dp"
        android:text="Message"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"/>
</LinearLayout>
```
</details>
<details>
<summary>model</summary>
<details>
<summary>AlarmDTO.kt</summary>

```
data class AlarmDTO (
    var destinationUid : String? = null,
    var userId : String? = null,
    var uid : String? = null,
    //0 : like alarm
    //1 : comment alarm
    //2 : follow alarm
    //3 : poke alarm
    var kind : Int? = null,
    var message : String? = null,
    var timestamp : Long? = null,
    var poke : Int? = null
)
```
</details>
<details>
<summary>ContentDTO.kt</summary>

```
//설명, 이미지주소, UID, UserID, 컨텐츠 업로드 시간, 좋아요(중복 O),댓글 관리 class
data class ContentDTO (var explain : String? = null,                            // 컨텐츠 설명 관리
                       var imageUrl : String? = null,                           // 이미지 주소 관리
                       var uid : String? = null,                                // 어느 유저(UID) 관리
                       var userId : String? = null,                             // 이미지 관리
                       var timestamp : Long? = null,                            // 컨텐츠 업로드 시간 관리
                       var favoriteCount : Int? = 0,
                       var pokeCount : Int? = 0,
                       var pokerCount : Int? = 0,
                       var favorites : MutableMap<String,Boolean> = HashMap()){        // 좋아요(중복) 방지 - 유저 확인
    //댓글 관리 -(유저(UID), 이메일, 댓글, 댓글 시간)
    data class Comment(var uid : String? = null,
                       var userId : String? = null,
                       var comment: String? = null,
                       var timestamp : Long? = null)
}
```
</details>
<details>
<summary>FollowDTO.kt</summary>

```
data class FollowDTO(
    var followerCount : Int = 0,
    var followers : MutableMap<String,Boolean> = HashMap(),

    var followingCount : Int = 0,
    var followings : MutableMap<String,Boolean> = HashMap()
)
```
</details>
<details>
<summary>PokeDTO.kt</summary>

```
//설명, 이미지주소, UID, UserID, 컨텐츠 업로드 시간, 좋아요(중복 O),댓글 관리 class
data class PokeDTO (var destinationUid : String? = null,
                    var uid : String? = null,
                    var userId : String? = null,
                    var pokeCount : Int? = 0,
                    var pokerCount : Int? = 0,
                    var poke : Map<String,Boolean> = HashMap())
```
</details>
</details>

### 📕 Image
<details>
<summary>제작 이미지</summary> 
<p align="center">
  <img src="https://github.com/Puest/Pleme/assets/127130407/5d07c8c6-54c2-4657-b7af-c252870ccd80">
</p>
</details>
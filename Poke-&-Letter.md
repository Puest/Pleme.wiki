# 🏷️ Poke & Letter
###  📗 콕 찌르기 & 편지
- 콕 찌르기 버튼을 통하여 다른 사용자에게 알림과 함께 찌른 횟수 증가
- 편지 버튼을 통해 사용자에게 제목과 내용의 제한을 두고 가벼운 소통 전달
- 알림을 통해 메시지 전달, 확인
- 연속으로 보내기를 통해 동시에 보내지는 것을 방지하기 위해 TimeOut을 설정
### 📘 Code
<details>
<summary>DetailViewFragment.kt</summary>

```
class DetailViewFragment : Fragment() {
    private var _binding: FragmentDetailBinding? = null
    private val binding get() = _binding!!

    var fragmentView: View? = null
    var firestore: FirebaseFirestore? = null
    var uid: String? = null
    var auth: FirebaseAuth? = null
    var currentUserUid: String? = null
    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View? {
        var view = LayoutInflater.from(activity).inflate(R.layout.fragment_detail, container, false)

        fragmentView =
            LayoutInflater.from(activity).inflate(R.layout.fragment_user, container, false)
        uid = arguments?.getString("destinationUid")
        firestore = FirebaseFirestore.getInstance()
        auth = FirebaseAuth.getInstance()
        currentUserUid = auth?.currentUser?.uid

        _binding = FragmentDetailBinding.inflate(inflater, container, false)
        val view2 = binding.root

        var counter: Int = 0
        val counterNum = binding.pokeCount


        binding.pokeBtn.setOnClickListener {
            binding.pokeBtn.isEnabled = false

            // 버튼 클릭 이벤트 처리 코드 작성
            var con_2 = dialog2(requireContext())
            con_2.showDialog()
            counter++
            counterNum.text = counter.toString()

            Handler(Looper.getMainLooper()).postDelayed({
                binding.pokeBtn.isEnabled = true
            }, 300000)
        }

        binding.noteBtn.setOnClickListener {
            binding.noteBtn.isEnabled = false
            // 버튼 클릭 이벤트 처리 코드 작성
            val con_3 = dialog3(requireContext())

            con_3.setOnClickListener(object : dialog3.OnDialogClickListener {
                override fun onCanceled() {
                    //"취소"
                    Handler(Looper.getMainLooper()).postDelayed({
                        binding.pokeBtn.isEnabled = true
                    }, 300000)
                }

            })

            con_3.setOnSendClickListener(object : dialog3.OnSendClickListener {
                override fun onSendClicked() {
                    // '보내기' 버튼이 클릭되었을 때 수행할 동작을 여기에 작성하세요.
                    val successPopup = sucess_1(requireContext())
                    successPopup.setOnClickListener(object : sucess_1.OnDialogClickListener {
                        override fun onClicked() {
                            // '확인' 버튼이 클릭되었을 때 수행할 동작을 여기에 작성하세요.
                        }
                    })
                    successPopup.showDialog()
                }

            })
            con_3.showDialog()
        }

        binding.setting.setOnClickListener {
            var setting = setting(requireContext())
            setting.showDialog()
        }

        binding.friend.setOnClickListener {
            val addDialog = add_f(requireContext())

            addDialog.setOnConfirmClickListener(object : add_f.OnConfirmClickListener {
                override fun onConfirmClicked() {
                    val successDialog = sucess_f(requireContext())
                    successDialog.setOnClickListener(object : sucess_f.OnDialogClickListener {
                        override fun onClicked() {
                            // 팝업 창이 닫힐 때 수행할 동작을 여기에 작성하세요.
                        }
                    })
                    successDialog.showDialog()
                }
            })

            addDialog.showDialog()
        }
        return view2

        return view
    }

    override fun onDestroyView() {
        super.onDestroyView()
        _binding = null
    }

}
```
</details>

<details>
<summary>fragment_detail.kt</summary>

```
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:layout_marginBottom="10dp"
    android:orientation="vertical">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="90dp"
        android:background="@drawable/border_2"
        android:orientation="vertical">

        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_weight="2"
            android:gravity="center">

            <ImageView
                android:id="@+id/detailviewitem_profile_image2"
                android:layout_width="50dp"
                android:layout_height="50dp"
                android:layout_margin="10dp"
                android:src="@mipmap/ic_launcher" />

            <TextView
                android:id="@+id/detailviewitem_profile_textView2"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_marginRight="150dp"
                android:text="Admin" />

            <LinearLayout
                android:layout_width="match_parent"
                android:layout_height="match_parent"
                android:layout_marginRight="10dp"
                android:gravity="right">

                <ImageButton
                    android:id="@+id/poke_btn"
                    android:layout_width="50dp"
                    android:layout_height="50dp"
                    android:layout_gravity="bottom"

                    android:layout_marginEnd="10dp"
                    android:background="@drawable/poke" />

                <ImageButton
                    android:id="@+id/note_btn"
                    android:layout_width="50dp"
                    android:layout_height="50dp"
                    android:layout_gravity="bottom"
                    android:background="@drawable/l_1"
                    android:backgroundTintMode="src_in" />
            </LinearLayout>

        </LinearLayout>

        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_weight="0.4">

            <TextView
                android:id="@+id/poke_text"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_marginStart="5dp"
                android:text="찌른 횟수 :" />

            <TextView
                android:id="@+id/poke_count"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_marginStart="5dp"
                android:text="0" />
            <!--찌른 횟수(숫자표기)-->
            <TextView
                android:id="@+id/poker_text"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_marginStart="5dp"
                android:gravity="center"
                android:text="찔린 횟수 :" />

            <TextView
                android:id="@+id/poker_count"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_marginStart="5dp"
                android:gravity="center"
                android:text="0 콕" />
        </LinearLayout>
    </LinearLayout>

    <ImageView
        android:id="@+id/setting"
        android:layout_width="50dp"
        android:layout_height="50dp"
        android:layout_gravity="right"
        android:layout_marginTop="350dp"
        android:layout_marginEnd="10dp"
        android:src="@drawable/setting" />

    <ImageView
        android:id="@+id/friend"
        android:layout_width="50dp"
        android:layout_height="50dp"
        android:layout_gravity="right"
        android:layout_marginTop="10dp"
        android:layout_marginEnd="10dp"
        android:src="@drawable/friend" />

</LinearLayout>
```
</details>

### 📕 Image
<details>
<summary>제작 이미지</summary> 
<p align="center">
  <img src="https://github.com/Puest/Pleme/assets/127130407/4271a15f-64a2-4668-809e-7b2c7f712dd1">
  <img src="https://github.com/Puest/Pleme/assets/127130407/d682ea80-2939-4f59-accc-d4f63580af3d">
</p>
</details>
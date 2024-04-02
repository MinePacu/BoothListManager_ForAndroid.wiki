### Fragment 및 ViewModel 목록

<table>
    <head>
        <tr>
            <th style='text-align: center'>폴더</th>
            <th style='text-align: center'>클래스 (<code>class</code>)</th>
            <th style='text-align: center'>설명</th>
        </tr>
    </head>
    <tbody>
        <tr>
            <td><code>home</code></td>
            <td><code>HomeFragment</code>, <code>HomeViewModel</code></td>
            <td>구글 API의 로그인 상태, 로드한 시트의 정보 등을 표기하는 페이지 관리</td>
        </tr>
        <tr>
            <td><code>Booth</code></td>
            <td><code>AddBoothFragment</code>, <code>AddBoothViewModel</code></td>
            <td>새로운 부스의 정보를 등록하는 페이지 관리</td>
        </tr>
        <tr>
            <td><code>>HyperLinkGenerator</code></td>
            <td><code>HyperLinkGeneratorFragment</code>, <code>HyperLinkGeneratorViewModel</code></td>
            <td>하이퍼링크 생성기, 업데이트 로그 생성기 등의 추가 도구들을 관리</td>
        </tr>
        <tr>
            <td><code>>SearchBooth</code></td>
            <td><code>SearchBoothFragment</code>, <code>SearchBoothViewModel</code></td>
            <td>이미 등록된 부스들을 검색하는 페이지 관리 <strong>(개발 중)<strong></td>
        </tr>
        <tr>
            <td rowspan=2><code>Settings</code></td>
            <td><code>SettingsFragment</code>, <code>SettingsViewModel</code></td>
            <td>설정 UI들을 구성하는 페이지 관리</td>
        </tr>
        <tr>
            <td><code>SettingssPreferenceFragment</code></td>
            <td>UI들로부터 받은 정보에 따라 SharedPreference에 저장 및 다른 객체들의 설정들을 변경하는 Fragment</td>
        </tr>
    </tbody>
</table>
<br/>

### HomeFragment

#### onCreateView
<table>
<tr><th style='text-align: center'>코드</th></tr>
<tr>
<td>        

```kotlin
override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?): View {
    val homeViewModel =
            ViewModelProvider(this).get(HomeViewModel::class.java)

    _binding = FragmentHomeBinding.inflate(inflater, container, false)
    val root: View = binding.root
    prefs = PreferenceManager.getDefaultSharedPreferences(requireContext())
    PreferenceManager.setDefaultValues(requireContext(), R.xml.preference, false)

    .....

    // 파이썬 시작되지 않았으면
    if (!Python.isStarted()) {
        // 파이썬 모듈 시작
        getContext()?.let { AndroidPlatform(it) }?.let { Python.start(it) }
    }
    
    // homeViewModel에 있는 구굴 API 로그인 여부가 false이면
    if (homeViewModel.isLoginToGoogleAPI == false) {
        // 다시 로드하기 버튼 비활성화
        binding.buttonReloadsheetInfo.isEnabled = false

        // 구글 API에 로그인
        homeViewModel.loginToGoogleAPI(root, binding.buttonReloadsheetInfo, binding.buttonReloadworksheetInfo)
    }

    // 시트 로드 여부가 false이면
    if (homeViewModel.isLoadedSheetId == false) {
        // 다시 로드하기 버튼을 비활성화
        binding.buttonReloadworksheetInfo.isEnabled = false

        // 설정에 있는 시트 ID를 값을 이용하여 시트를 로드
        prefs.getString("sheetId", "")?.let {
            homeViewModel.getSheet(root, it, prefs.getString("sheetNumber", "")!!.toInt())
        }
    }
}   
```
</td>
</table>
<br/>

### HomeViewModel

#### loginToGoggleAPI

<table>
<tr><th colspan=2 style='text-align: center'><code>loginToGoggleAPI</code></th><tr>

<tr>
<td style='text-align: center'>정의</td>
<td>

```kotlin
fun loginToGoggleAPI(view: View, buttonReadSheetInfo Button, buttonReloadWorkSheetInfo: Button)
```
</td>
</tr>

<tr>
<td style='text-align: center'>매개 변수</td>
<td>
<li><code>view</code>: <code>SnackBar</code>를 출력할 <code>View</code>
<li><code>buttonReadSheetInfo</code>: 시트 정보를 다시 불러오는 버튼 (<code>Button</code>)
<li><code>buttonReloadWorkSheetInfo</code>: 워크시트 정보를 다시 불러오는 버튼 (<code>Button</code>)
</td>
</tr>

<tr>
<td style='text-align: center'>설명</td>
<td>구글 API에 로그인합니다.</td>
</tr>
</table>

#### getSheet

<table>
<tr><th colspan=2 style='text-align: center'><code>getSheet</code></th><tr>

<tr>
<td style='text-align: center'>정의</td>
<td>

```kotlin
fun getSheet(view : View, sheetId: String, sheetNumber: Int)
```
</td>
</tr>

<tr>
<td style='text-align: center'>매개 변수</td>
<td>
<li><code>view</code>: <code>SnackBar</code>를 출력할 <code>View</code>
<li><code>sheetId</code>: 로드할 시트의 ID (<code>String</code>)
<li><code>sheetNumber</code>: 시트 내에서 워크 시트의 인덱스  (<code>Int</code>)
</td>
</tr>

<tr>
<td style='text-align: center'>설명</td>
<td>구글 API를 이용하여 매개 변수에서 지정한 시트의 워크 시트의 정보를 가져옵니다.</td>
</tr>
</table>

#### getWorksheetTitle

<table>
<tr><th colspan=2 style='text-align: center'><code>getWorksheetTitle</code></th><tr>

<tr>
<td style='text-align: center'>정의</td>
<td>

```kotlin
fun getWorksheetTitle(view: View, isLoadedSheetInfo: Boolean)
```
</td>
</tr>

<tr>
<td style='text-align: center'>매개 변수</td>
<td>
<li><code>view</code>: <code>SnackBar</code>를 출력할 <code>View</code>
<li><code>isLoadedSheetInfo</code>: 시트가 한 번이라도 로드된 적이 있는지 여부 (<code>Boolean</code>)
</td>
</tr>

<tr>
<td style='text-align: center'>설명</td>
<td>함수 <code>getSheet()</code> 를 이용해 가져온 객체에서 타이틀을 가져와 UI에 반영합니다.</td>
</tr>
</table>
<br/>

### AddBoothFragment
#### onCreateView
<table>
<tr><th style='text-align: center'>코드</th></tr>
<tr>
<td>        

```kotlin
override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?): View {
    val addboothViewModel =
            ViewModelProvider(this).get(AddBoothViewModel::class.java)

    _binding = FragmentAddboothBinding.inflate(inflater, container, false)
    val root: View = binding.root

    val prefs = PreferenceManager.getDefaultSharedPreferences(requireContext())

    // 리스트 및 textField에 넣기 위한 어댑터 정의
    val items = arrayOf("선입금", "통판")
    val adapter = ArrayAdapter(requireContext(), R.layout.list_sheettype, items)

    // textField에 어댑터 설정
    (binding.selectionSheet.editText as? AutoCompleteTextView)?.setAdapter(adapter)

    // 모든 텍스트 필드 비우기
    emptyTextButton.setOnClickListener {
        binding.editBoothNumber.editText?.setText("")
        binding.editBoothName.editText?.setText("")
        binding.editGenre.editText?.setText("")
        binding.editInfoLabel.editText?.setText("")
        binding.editInfoLabel.editText?.setText("")
        binding.editPreOrderDate.editText?.setText("")
        binding.editPreOrderLabel.editText?.setText("")
        binding.editPreOrderLink.editText?.setText("")
    }

    addboothButton.setOnClickListener{
        // 모든 텍스트 필드에서 텍스트 가져오기
        val boothnumber = binding.editBoothNumber.editText?.text.toString()
        val boothname = binding.editBoothName.editText?.text.toString()
        val genre = binding.editGenre.editText?.text.toString()
        val yoil = binding.YoilGroup.checkedRadioButtonId
        val infolabel = binding.editInfoLabel.editText?.text.toString()
        val infolink = binding.editInfoLink.editText?.text.toString()
        val preorder_label = binding.editPreOrderLabel.editText?.text.toString()
        val preorder_link = binding.editPreOrderLink.editText?.text.toString()

        // 참가 요일은 Radio 버튼에서 선택된 것에 따라 텍스트 설정
        var new_yoil  = ""
        when {
            yoil == binding.FesInSaturday.id -> new_yoil = "토"
            yoil == binding.FesInSunday.id -> new_yoil = "일"
            yoil == binding.FesInboth.id -> new_yoil = "토/일"
        }

        // 마감 일자 및 시간은 DatePicker 및 TimePicker에서 선택한 값을 가져와 설정
        var preorder_date = ""
        when {
            binding.editPreOrderClock.text.toString() != "" -> preorder_date = binding.editPreOrderDate.text.toString() + "//" + binding.editPreOrderClock.text.toString()
            else -> preorder_date = binding.editPreOrderDate.text.toString()
        }

        // 부스 정보 정의
        val boothInfo = BoothInfo(boothnumber, boothname, genre, new_yoil, 
                                infolabel, infolink, preorder_date, preorder_label, preorder_link)

        Log.d("Debug", "BoothInfo : " + boothInfo.toString())

        // 로딩 창 호출
        customProgressPage?.show()

        // 설정에 시트 ID 저장 및 부스 추가 함수 호출
        PythonClass.setVariable("sheetId", prefs.getString("sheetId", ""))
        addboothViewModel.addBoothInfoToSheet(root, customProgressPage,boothInfo)
    }

    binding.addPreorderdateButton.setOnClickListener {
        // 날짜 선택 창 정의 및 빌드
        val datepicker = MaterialDatePicker.Builder.datePicker()
            .setSelection(MaterialDatePicker.todayInUtcMilliseconds())
            .setTitleText("마감 일자 선택")
            .build()

        // 날짜 선택 후 확인 버튼을 누르면 호출할 로직 정의
        datepicker.addOnPositiveButtonClickListener {
            // 날짜 형식 선택 및 저장
            val sdf = SimpleDateFormat("M/d(EEE)", Locale.KOREA)
            val date = sdf.format(it)

            // 텍스트 필드에 출력
            binding.editPreOrderDate.setText(date)
        }

        // 날짜 선택하는 창 출력
        datepicker.show(parentFragmentManager, "Tag")
    }
    binding.addPreorderclockButton.setOnClickListener {
        // 시간을 선택하는 창 정의 및 빌드
        val timepicker = MaterialTimePicker.Builder().setTimeFormat(TimeFormat.CLOCK_24H)
            .setHour(12).setMinute(0)
            .setTitleText("마감 시간 선택")
            .build()

        // 시간을 선택한 후, 확인 버튼을 누르면 호출할 로직 정의
        timepicker.addOnPositiveButtonClickListener {
            // 분 값이 0이 아니면
            if (timepicker.minute != 0) {
                // 문자열에 분이라는 값을 붙이기
                binding.editPreOrderClock.setText(timepicker.hour.toString() + "시 " + timepicker.minute.toString() + "분")
            } else {
                // 문자열에 `시`만 붙이기
                binding.editPreOrderClock.setText(timepicker.hour.toString() + "시")
            }
        }

        // 시간을 선택하는 창 출력
        timepicker.show(parentFragmentManager, "Tag")
    }
}
```
</td>
</table>
<br/>

#### textWatcher

<table>
<tr><th colspan=2 style='text-align: center'><code>textWatcher</code></th><tr>

<tr>
<td style='text-align: center'>정의</td>
<td>

```kotlin
fun textWatcher()
```
</td>
</tr>

<tr>
<td style='text-align: center'>설명</td>
<td>UI 요소인 <code>editTextBoothName</code>, <code>editTextGenre</code>의 텍스트를 감시하는 함수</td>
</tr>
</table>
<br/>

### HyperLinkGeneratorFragment

#### onCreateView
<table>
<tr><th style='text-align: center'>코드</th></tr>
<tr>
<td>        

```kotlin
override fun onCreateView(
    inflater: LayoutInflater,
    container: ViewGroup?,
    savedInstanceState: Bundle?): View {
        val hyperLinkGeneratorViewModel =
            ViewModelProvider(this).get(HyperLinkGeneratorViewModel::class.java)

        _binding = FragmentHyperlinkgeneratorBinding.inflate(inflater, container, false)
        val root: View = binding.root
        val customProgressPage = this.context?.let { ProgressPage(it) }

    binding.filledCopyToClipBoardButton.setOnClickListener {
        // 설정 로드
        val prefs = PreferenceManager.getDefaultSharedPreferences(requireContext())
        var copiedString = ""

        // 시트 넘버, 부스 셀 넘버가 비어 있지 않으면
        if ((binding.editLinkSheetnumber.text.toString() != "") &&
            (binding.editLinkBoothCell.text.toString() != "")) {

            // 시트 Id 및 시트 넘버 로드
            val sheetId = prefs.getString("sheetId", "")
            val sheetNumber = binding.editLinkSheetnumber.text.toString().toInt()

            // gid 로드
            customProgressPage?.show()
            val job = hyperLinkGeneratorViewModel.getGid(root, requireContext(),
                sheetId!!, sheetNumber, binding.editLinkBoothCell.text.toString(), binding.editLinklabel.text.toString())
            if (job.isCompleted) {
                customProgressPage?.hide()
            }
        }
        // 링크 라벨이 비어있지 않으면 
        else if (binding.editLinklabel.text.toString() != "") {
            // 함수 문자열 정의 및 클립보드에 복사
            copiedString =
                "=HYPERLINK(\"" + binding.editLink.text.toString() + "\", \"" + binding.editLinklabel.text.toString() + "\")"
            hyperLinkGeneratorViewModel.textCopyThenPost(requireContext(), copiedString)
        } else {
            Snackbar.make(root, "하이퍼링크 함수를 만들 수 없습니다. [시트 넘버, 시트 a1 값] 또는 링크 라벨이 빈 칸이 아니여야 합니다.", Snackbar.LENGTH_SHORT)
                .show()
        }
    }

    // 모든 텍스트 필드 비우기
    binding.EmptyTextFieldButton.setOnClickListener {
        binding.editLinkSheetnumber.setText("")
        binding.editLinkBoothCell.setText("")
        binding.editLinklabel.setText("")
        binding.editLink.setText("")
    }

    // 업데이트 로그 수동 추가 버튼에 할당
    binding.filledAddUpdateLogButton.setOnClickListener {
        // 로딩 창의 뒷 배경을 투명하게 변경
        customProgressPage?.window?.setBackgroundDrawable(
            ColorDrawable(Color.TRANSPARENT)
        )

        // 로딩 창 출력
        customProgressPage?.show()

        // 업데이트 로그 추가
        hyperLinkGeneratorViewModel.addUpdateLog(
            root, customProgressPage,
            binding.editBoothnameUpdate.text.toString(), binding.editLinkUpdate.text.toString(), binding.editOffsetUpdate.text.toString().toInt())
    }

    // 업데이트 로그 수동 추가 버튼에 할당
    binding.filledAddUpdateLogButton.setOnClickListener {
        // 로딩 창의 뒷 배경을 투명하게 변경
        customProgressPage?.window?.setBackgroundDrawable(
            ColorDrawable(Color.TRANSPARENT)
        )

        // 로딩 창 출력
        customProgressPage?.show()

        // 업데이트 로그 추가
        hyperLinkGeneratorViewModel.addUpdateLog(
            root, customProgressPage,
            binding.editBoothnameUpdate.text.toString(), binding.editLinkUpdate.text.toString(), binding.editOffsetUpdate.text.toString().toInt())
    }
}
```
</td>
</table>
<br/>

### SettingsFragment
#### onCreateView

<table>
<tr><th style='text-align: center'>코드</th></tr>
<tr>
<td>        

```kotlin
// 설정 xml 파일과 SettingsPreferenceFragment를 바탕으로 트랜젝션 시작
parentFragmentManager.beginTransaction()
            .replace(R.id.preferences_layout, SettingsPreferenceFragment())
            .commit()
```
</td>
</table>

### SettingsPreferenceFragment
#### onCreatePreferences

<table>
<tr><th style='text-align: center'>코드</th></tr>
<tr>
<td>        

```kotlin
override fun onCreatePreferences(savedInstanceState: Bundle?, rootKey: String?) {
    setPreferencesFromResource(R.xml.preference, rootKey)

    // rootKey 가 null 이면 각 Key 값에 해당하는 Preference 할당
    if (rootKey == null) {
        sheetIdPreference = findPreference("sheetId")

        sheetNumberPreference = findPreference("sheetNumber")
        sheetStartIndex = findPreference("sheetStartIndex")

        updateSheetNumberPreference = findPreference("updateSheetNumber")
        updateSheetNamePreference = findPreference("updateSheetName")
        updateSheetStartIndexPreference = findPreference("updateSheetStartIndex")
        updateLogType = findPreference("updateLogType")

        mail_order_sheetNumber = findPreference("mail_order_sheet_Index")

        update_mail_order_sheetIndex = findPreference("update_mail_order_sheetIndex")
        update_mail_order_sheetStartIndex = findPreference("update_mail_order_SheetStartIndex")
    }

    prefs = PreferenceManager.getDefaultSharedPreferences(requireContext())
}
```
</td>
</table>

<table>
<tr><th style='text-align: center'>코드</th></tr>
<tr>
<td>        

```kotlin
// Key 에 해당하는 값이 달라지면 호출하는 Listener를 정의 
val prefListener =
    SharedPreferences.OnSharedPreferenceChangeListener { sharedPreferences, key ->
        when (key) {
            "sheetId" -> {
                // 설정할 값 불러오기
                val sheetId_Set = prefs.getString("sheetId", "")
                
                // 파이썬 모듈에 저장
                try {
                        PythonClass.setVariable("sheetId", sheetId_Set)
                } catch (e: PyException) {
                    Result.Error(Exception(e.message))
                }
            }
            .....
        }
    }
```
</td>
</table>

#### onResume, onPause
<table>
<tr><th style='text-align: center'>코드</th></tr>
<tr>
<td>        

```kotlin
override fun onResume() {
    super.onResume()

    // 설정 값이 변경되는 것을 감시하는 Listener 등록
    prefs.registerOnSharedPreferenceChangeListener(prefListener)
}

override fun onPause() {
    super.onPause()
    
    // 설정 값이 변경되는 것을 감시하는 Listener 등록 해제
    prefs.unregisterOnSharedPreferenceChangeListener(prefListener)
}
```
</td>
</table>
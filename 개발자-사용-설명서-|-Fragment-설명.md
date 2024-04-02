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
<tr>
<td>코드</td>
<td>        

```kotlin
val textView_Something: TextView = binding.Something
homeViewModel.text_Something.observe(viewLifecycleOwner) {
    textView_Something.text = it
}
```
</td>
</tr>

<tr>
<td>설명</td>
<td><code>ViewModel</code>에서 객체를 수정할 수 있도록 바인딩하는 코드</td>
</tr>
</table>

<table>
<tr>
<td>코드</td>
<td>        

```kotlin
if (!Python.isStarted()) {
    getContext()?.let { AndroidPlatform(it) }?.let { Python.start(it) }
}
```
</td>
</tr>

<tr>
<td>설명</td>
<td>파이썬 인스턴스가 시작되지 않은 경우, 파이썬 인스턴스를 활성화하는 코드</td>
</tr>
</table>


<table>
<tr>
<td>코드</td>
<td>        

```kotlin
if (homeViewModel.isLoginToGoogleAPI == false) {
    binding.buttonReloadsheetInfo.isEnabled = false
    homeViewModel.loginToGoogleAPI(root, binding.buttonReloadsheetInfo, binding.buttonReloadworksheetInfo)
}

if (homeViewModel.isLoadedSheetId == false) {
    binding.buttonReloadworksheetInfo.isEnabled = false
    prefs.getString("sheetId", "")?.let {
        homeViewModel.getSheet(root, it, prefs.getString("sheetNumber", "")!!.toInt())
    }
}
```
</td>
</tr>

<tr>
<td>설명</td>
<td><code>ViewModel</code>의 로그인 및 시트 로드 여부 플래그가 <code>false</code>이면<br/><code>ViewModel</code>에 정의된 로그인 함수 및 시트 로드 함수를 호출함 </td>
</tr>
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
<tr>
<td>코드</td>
<td>        

```kotlin
val items = arrayOf("선입금", "통판")
val adapter = ArrayAdapter(requireContext(), R.layout.list_sheettype, items)

(binding.selectionSheet.editText as? AutoCompleteTextView)?.setAdapter(adapter)
```
</td>
</tr>

<tr>
<td>설명</td>
<td>시트 방식 <code>DropDown</code> 메뉴에 들어가는 요소를 정의한 후, <code>DropDown</code> 메뉴에 할당</td>
</tr>
</table>

<table>
<tr>
<td>코드</td>
<td>        

```kotlin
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
```
</td>
</tr>

<tr>
<td>설명</td>
<td>각 텍스트 필드를 비우는 기능을 버튼에 클릭하면 호출하는 로직으로 할당</td>
</tr>
</table>

<table>
<tr>
<td>코드</td>
<td>        

```kotlin
addboothButton.setOnClickListener{
    val boothnumber = binding.editBoothNumber.editText?.text.toString()
    val boothname = binding.editBoothName.editText?.text.toString()
    val genre = binding.editGenre.editText?.text.toString()
    val yoil = binding.YoilGroup.checkedRadioButtonId
    val infolabel = binding.editInfoLabel.editText?.text.toString()
    val infolink = binding.editInfoLink.editText?.text.toString()
    val preorder_label = binding.editPreOrderLabel.editText?.text.toString()
    val preorder_link = binding.editPreOrderLink.editText?.text.toString()

    var new_yoil  = ""
    when {
        yoil == binding.FesInSaturday.id -> new_yoil = "토"
        yoil == binding.FesInSunday.id -> new_yoil = "일"
        yoil == binding.FesInboth.id -> new_yoil = "토/일"
    }

    var preorder_date = ""
    when {
        binding.editPreOrderClock.text.toString() != "" -> preorder_date = binding.editPreOrderDate.text.toString() + "//" + binding.editPreOrderClock.text.toString()
        else -> preorder_date = binding.editPreOrderDate.text.toString()
    }

    val boothInfo = BoothInfo(boothnumber, boothname, genre, new_yoil, 
                              infolabel, infolink, preorder_date, preorder_label, preorder_link)

    Log.d("Debug", "BoothInfo : " + boothInfo.toString())
    customProgressPage?.show()

    PythonClass.setVariable("sheetId", prefs.getString("sheetId", ""))
    addboothViewModel.addBoothInfoToSheet(root, customProgressPage,boothInfo)
}
```
</td>
</tr>

<tr>
<td>설명</td>
<td>부스 추가 버튼에 기능을 할당하는 코드<br/>
각 <code>TextField</code>에서 입력한 텍스트 받은 후, <code>BoothInfo</code> 객체를 만든 뒤에, <code>ViewModel</code>에 있는 <code>addBoothIntoSheet()</code> 함수를 호출한다.
</td>
</tr>
</table>
<br/>
<table>
<tr>
<td>코드</td>
<td>        

```kotlin
binding.addPreorderdateButton.setOnClickListener {
    val datepicker = MaterialDatePicker.Builder.datePicker()
        .setSelection(MaterialDatePicker.todayInUtcMilliseconds())
        .setTitleText("마감 일자 선택")
        .build()

    datepicker.addOnPositiveButtonClickListener {
        val sdf = SimpleDateFormat("M/d(EEE)", Locale.KOREA)
        val date = sdf.format(it)

        binding.editPreOrderDate.setText(date)
    }

    datepicker.show(parentFragmentManager, "Tag")
}
```
</td>
</tr>

<tr>
<td>설명</td>
<td>날짜 추가 버튼을 누르면 <code>DatePicker</code>를 출력하며 <code>확인</code> 버튼을 누르면 <code>editPreOrderDate</code>에 넣도록 하는 코드</td>
</tr>
</table>

<table>
<tr>
<td>코드</td>
<td>        

```kotlin
binding.addPreorderclockButton.setOnClickListener {
    val timepicker = MaterialTimePicker.Builder().setTimeFormat(TimeFormat.CLOCK_24H)
        .setHour(12).setMinute(0)
        .setTitleText("마감 시간 선택")
        .build()

    timepicker.addOnPositiveButtonClickListener {
        if (timepicker.minute != 0) {
            binding.editPreOrderClock.setText(timepicker.hour.toString() + "시 " + timepicker.minute.toString() + "분")
        } else {
            binding.editPreOrderClock.setText(timepicker.hour.toString() + "시")
        }
    }

    timepicker.show(parentFragmentManager, "Tag")
}
```
</td>
</tr>

<tr>
<td>설명</td>
<td>시간 추가 버튼을 누르면 <code>TimePicker</code>를 출력하며 <code>확인</code> 버튼을 누르면 <code>editPreOrderClock</code>에 넣도록 하는 코드</td>
</tr>
</table>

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
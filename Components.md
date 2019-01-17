### Php IControl[link]<br>
public function props(): array {<br>
&nbsp;&nbsp;&nbsp;&nbsp;$props['myComponent'] = ['label' => $this->translatorRepository->translate('myLabel'),<br>
&nbsp;&nbsp;&nbsp;&nbsp;return $props;<br>
}<br>
<br>
public function handleState(): void {<br>
&nbsp;&nbsp;&nbsp;&nbsp;if(empty($state = json_decode(file_get_contents('php://input'), true))) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$state['myText'] = 'default text of my input';<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$state['myCheckbox'] = 1;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...initialization logic...<br>
&nbsp;&nbsp;&nbsp;&nbsp;} else { <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...submit logic...<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$state['message'] = $this->translatorRepository->translate('Data succesfully stored');<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
}<br>
### Javascript<br>
{this.Autocomplete(this.props.data.myAutocomplete, this.state.myAutocomplete)}<br>
{this.Checkbox(this.props.data.myCheckbox, this.state.myCheckbox)}<br>
{this.Message(this.props.data.message, this.state.message)}<br>
{this.Phone(this.props.data.phone.isPhone, this.state.phone)}<br>
{this.Required(this.props.data.myText.required, this.state.myText)}<br>
{this.Text(this.props.data.myText, this.state.myText)}<br>
{this.Warning(this.state.warning)}<br>


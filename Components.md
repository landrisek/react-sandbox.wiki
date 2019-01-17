### Php IControl[link]<br>
public function props(): array {<br>
&nbsp;&nbsp;&nbsp;&nbsp;$props['myComponent'] = ['label' => $this->translatorRepository->translate('myLabel'),<br>
&nbsp;&nbsp;&nbsp;&nbsp;return $props;<br>
}<br>
<br>
public function handleState(): void {<br>
&nbsp;&nbsp;&nbsp;&nbsp;if(empty($state = json_decode(file_get_contents('php://input'), true))) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$state['myInput'] = 'default text of my input';<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...initialization logic...<br>
&nbsp;&nbsp;&nbsp;&nbsp;} else { <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...submit logic...<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$state['message'] = $this->translatorRepository->translate('Data succesfully stored');<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
}<br>
### Javascript<br>
                  {this.Autocomplete(this.props.data.city, this.state.city)}
{this.Message(this.props.data.message, this.state.message)}<br>
{this.Required(this.props.data.name.required, this.state.name)}
{this.Text(this.props.data.nick, this.state.nick)}
                  {this.Warning(this.state.warning)}
                  {this.Text(this.props.data.phone, this.state.phone)}
                  {this.Phone(this.props.data.phone.isPhone, this.state.phone)}
                  {this.Autocomplete(this.props.data.city, this.state.city)}
                  {this.Checkbox(this.props.data.chalet, this.state.chalet)}


### Upload in php IControl[link]<br>
public function props(): array {
&nbsp;&nbsp;&nbsp;&nbsp;$props['myUpload'] = ['label' => $this->translatorRepository->translate('myUpload'), &nbsp;&nbsp;&nbsp;&nbsp;'linḱ' => $this->link('upload')];<br>
return $props;<br>
}<br>
public function handleUpdate(): void {
&nbsp;&nbsp;&nbsp;&nbsp;file_put_contents($this->tempDir . '/temporary', base64_decode(preg_replace('#^data:image/\w+;base64,#i', '', file_get_contents('php://input'))));<br>
&nbsp;&nbsp;&nbsp;&nbsp;}
public function handleState(): void {
&nbsp;&nbsp;&nbsp;&nbsp;if(!empty($state = json_decode(file_get_contents('php://input'), true))) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;}
### Minimum in javascript<br>
{this.Upload(this.props.data.photo, this.state.photo)}<br/><br>
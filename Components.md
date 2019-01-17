### Php IControl[link]<br>
public function props(): array {<br>
&nbsp;&nbsp;&nbsp;&nbsp;$props['myComponent'] = ['label' => $this->translatorRepository->translate('myLabel'),<br>
&nbsp;&nbsp;&nbsp;&nbsp;return $props;<br>
}<br>
<br>
public function handleState(): void {<br>
&nbsp;&nbsp;&nbsp;&nbsp;if(empty($state = json_decode(file_get_contents('php://input'), true))) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...initialization logic...<br>
&nbsp;&nbsp;&nbsp;&nbsp;} else { <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$state['message'] = $this->translatorRepository->translate('Data succesfully stored');<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
}<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;file_get_contents('php://input'))));<br>
&nbsp;&nbsp;&nbsp;&nbsp;$this->presenter->sendResponse(new \Nette\Application\Responses\JsonResponse([]));<br>
}<br>
<br>
public function handleState(): void {<br>
&nbsp;&nbsp;&nbsp;&nbsp;if(!empty($state = json_decode(file_get_contents('php://input'), true))) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$image = new \Imagick($this->tempDir . '/temporary');<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$image->setImageFormat('jpg');<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;header('Content-Type: image/jpg');<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$image->resizeImage($width, $height);<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;file_put_contents($path, $image->getImageBlob());<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->presenter->sendResponse(new \Nette\Application\Responses\JsonResponse([]));<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
}<br>
### Upload in javascript<br>
{this.Upload(this.props.data.photo, this.state.photo)}<br>
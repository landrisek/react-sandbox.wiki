### Inject component in controller [nette 3.0](https://github.com/nette/nette)<br>
abstract class BasePresenter {<br>
&nbsp;&nbsp;&nbsp;&nbsp;protected function startup(): void {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;parent::startup();<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->addComponent($this->myFormFactory->create(), 'myForm');<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;protected function inject(string $component): IPresenter {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->props[$component] = $this[$component]->props();<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->props[$component]['_state'] = $this[$component]->link('state!');<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return $this;<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
}<br>
### Create component in react<br>
import {Control} from 'react-sandbox/components/Control.jsx'<br>
export default class MyForm extends Control {<br>
&nbsp;&nbsp;&nbsp;&nbsp;constructor(props) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;super(props)<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;render() {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return (`<form>`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{this.Text(this.props.data.name, this.state.name)}<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`</form>`<br>
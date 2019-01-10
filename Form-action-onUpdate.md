import {Form} from './react-sandbox/Form.jsx'<br>
import React from 'react'<br>
<br>
export default class MyForm extends Form {<br>
&nbsp;&nbsp;&nbsp;&nbsp;constructor(props) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;super(props)<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;update(state) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;state.message = ''; state.warning = '';<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return state<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
}<br>
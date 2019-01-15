### Field to validate in php<br>
$props['myField'] = ['label' => 'myLabel'];<br>
### Field to validate in js<br>
<MyComponent data={this.Build(document.getElementById('myComponent').getAttribute('props'))} />
### Equal in php<br>
$props['myField']['equal'] = 'My Field is not equal!';<br>
### Equal in javascript<br>
render() {<br>
&nbsp;&nbsp;&nbsp;&nbsp;{this.Text(this.props.data.fieldToComapre, this.state.fieldToCompare)}<br>
&nbsp;&nbsp;&nbsp;&nbsp;{this.Text(this.props.data.myField, this.state.myField)}<br>
&nbsp;&nbsp;&nbsp;&nbsp;{this.Equal(this.props.data.myField.equal, this.state.myField, this.state.fieldToCompare)}<br>
}<br>
### Minimum in php<br>
$props['myField']['minimum'] = ['value' => 3, 'message' => 'Value is shorter than 3!'];<br>
### Minimum in javascript<br>
{this.Minimum(this.props.data.myField, this.state.myField)}<br>
### Field to validate in php<br>
$props['myField'] = ['label' => 'myLabel'];<br>
### Equal in php<br>
$props['myField']['equal'] = 'My Field is not equal!';<br>
### Equal in javascript<br>
render() {<br>
&nbsp;&nbsp;&nbsp;&nbsp;{this.Text(this.props.fieldToComapre, this.state.fieldToCompare)}<br>
&nbsp;&nbsp;&nbsp;&nbsp;{this.Text(this.props.myField, this.state.myField)}<br>
&nbsp;&nbsp;&nbsp;&nbsp;{this.Equal(this.props.myField.equal, this.state.myField, this.state.fieldToCompare)}<br>
}<br>
### Minimum in php<br>
$props['myField']['minimum'] = ['value' => 3, 'message' => 'Value is shorter than 3!'];<br>
### Minimum in javascript<br>
{this.Minimum(this.props.myField, this.state.myField)}<br>
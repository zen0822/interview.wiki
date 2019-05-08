## Controlled Components [受控组件](https://facebook.github.io/react/docs/forms.html)

在 HTML 中，表单元素（如<input>、 <textarea> 和 <select>）之类的表单元素通常自己维护 state，并根据用户输入进行更新。而在 React 中，可变状态（mutable state）通常保存在组件的 state 属性中，并且只能通过使用 setState()来更新。

我们可以把两者结合起来，使 React 的 state 成为“唯一数据源”。渲染表单的 React 组件还控制着用户输入过程中表单发生的操作。被 React 以这种方式控制取值的表单输入元素就叫做“受控组件”。

## Uncontrolled Components 不受控组件

在大多数情况下，我们推荐使用受控组件来实现表单。在受控组件中，表单数据由 React 组件处理。另外一个可选项是不受控组件，其表单数据由DOM元素本身处理。

不同于对每次状态处理都需要编写事件处理函数程序，在不受控组件中，你可以使用[ref](https://facebook.github.io/react/docs/refs-and-the-dom.html)从DOM获得表单数据。

例如，在不受控组件中，以下代码可以输入名字:

```javascript{8,17}
class NameForm extends React.Component {
  constructor(props) {
    super(props);
    this.handleSubmit = this.handleSubmit.bind(this);
  }

  handleSubmit(event) {
    alert('A name was submitted: ' + this.input.value);
    event.preventDefault();
  }

  render() {
    return (
      <form onSubmit={this.handleSubmit}>
        <label>
          Name:
          <input type="text" ref={(input) => this.input = input} />
        </label>
        <input type="submit" value="Submit" />
      </form>
    );
  }
}
```

因为不受控组件的数据来源是DOM元素，使用不受控组件时很容易实现 React 代码与非 React 代码的集成。如果你能希望的是快速开发，但不要求代码质量，不受控组件可以一定程度上减少代码量。否则。你应该使用受控组件。

### 不受控组件需要定义默认值，这样就可以不会降低组件渲染性能

在 React 渲染的生命周期中，表单元素的 value 值将会覆盖 DOM 中的 value 值。在不受控组件中，你可能希望 React 有初始值，但随后不控制更新。在这种情况下，你需要使用 `defaultValue` 属性而不是 `value` 属性。

```javascript
render() {
  return (
    <form onSubmit={this.handleSubmit}>
      <label>
        Name:
        <input
          defaultValue="Bob"
          type="text"
          ref={(input) => this.input = input} />
      </label>
      <input type="submit" value="Submit" />
    </form>
  );
}
```

同样，`<input type="checkbox">`和`<input type="radio">`支持`defaultChecked`属性，而`<select>`支持`defaultValue`。
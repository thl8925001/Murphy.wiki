## 生命周期
**render:** getDefaultProps => getInitialState => componentWillMount => render => componentDidMount

**props change:** componentWillReceiveProps => shouldComponentUpdate => componentWillUpdate => render => componentDidUpdate

**state change：** shouldComponentUpdate => componentWillUpdate => render => componentDidUpdate

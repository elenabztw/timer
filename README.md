# React Timer Component

A simple React class component that displays the current time and updates every second. This component demonstrates the use of **class components**, **state**, and **lifecycle methods** in React.

---

## Features

* Displays the current local time in `HH:MM:SS` format.  
* Updates the time automatically every second using `setInterval`.  
* Cleans up the interval when the component is unmounted using `componentWillUnmount`.

---

## Code Example

```javascript
import { Component } from 'react';

export default class Timer extends Component {
    constructor(props) {
        super(props);
        this.state = {
            time: new Date().toLocaleTimeString()
        }
    }

    componentDidMount() {
        this.timerID = setInterval(() => this.tick(), 1000)
    }

    componentWillUnmount() {
        clearInterval(this.timerID)
    }

    tick() {
        this.setState({time: new Date().toLocaleTimeString()})
    }

    render() {
        return <p className='Time'>{this.state.time}</p>
    }
}


# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react/README.md) uses [Babel](https://babeljs.io/) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

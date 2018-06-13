****This was our first attempt at building forms in react. It did work, however after some advice from the coaches we discovered there was a better way of structuring our React application. However, we thought it was worth sharing this with you anyway.****

One of the essential features of acebook is the ability to add a new post. In order to do this we needed to create a form with an input box and a submit button to submit it to our database. A React app is built by making a re-usable components and rendering them on the page. The dialog component consists of four parts, the constructor, the render function and the handleChange and handleSubmit event functions. 

* The constructor initializes the state of the function (in this case to an empty string. It also binds the two event handlers to the instance of the component. The code looks like this:
```
constructor(props) {
        super(props);
        this.state = {value: ''};

        this.handleChange = this.handleChange.bind(this);
        this.handleSubmit = this.handleSubmit.bind(this);
    }
```
* The handleChange event handler registers a change on every keystroke in the form and updates the state accordingly. 
```
   handleChange(event) {
        this.setState({value: event.target.value});
    }
```
* The handleSubmit event handler raises an alert when the form is submitted and returns the state. The alert is not part of our MVP but was rather a way of making sure the state is being saved and the form is working. The plan was for this event to post the state to our database. 
```
   handleSubmit(event) {
        alert('a comment was submitted ' + this.state.value);
        event.preventDefault();
    }
```
* The render function simply exports the form and links the two event handlers to the form. 
```
    render() {
        return(
            <form onSubmit={this.handleSubmit}>
                <label>
                    Post:
                    <input type="text" value={this.state.value} onChange={this.handleChange}/>
                </label>
                <input type="submit" value="Submit"/>
            </form>
        )
    }
```

The dialog component was then rendered along with the posts component in a wrapper component before being rendered in the app. This approach worked but caused us problems when we tried to refresh the page after the form was submitted. 
 
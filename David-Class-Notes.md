# Notes for First Class (10.25)

## Structure of Code
* FlowRouter
* ReactLayout
  - [kadira:react-layout](<kadira:react-layout>)
  - Jsx
* lib folder
  - load in the first place
  - both for server and client
* var
  - global
  - local
* props is dedicated to router URL param
  - Usage: this.props.username
* data is dedicated to router subscribe 
  - Usage: this.data.activeChats.length
  - activeChats: ChatList.find({}).fetch()
* FlowRouter.getParam(‘username’) 
  - get the param from URL like /players/:username
* /:special?  
  - ？this can be optional 

## How to comment in return
```
{/* <AvatarComponent color="red" /> */}
```

## map usage
```
var loglines = this.data.chatlogs.map( chatline => {
	var str =
		<div className="chatline" key={chatline._id} >
			{chatline.text}
		</div>
	return str;
})

return loglines;
```

## React
```
<div style={{color:'red'}}>This is some text!</div>
<p style={{color:'red'}}>Player Name: {this.props.myname}</p>
ReactLayout.render(TopComponent)
ReactLayout.render(
			MainLayout, {
				content: <PlayerListComponent/>
			}
		)

MainLayout = React.createClass({
	render() {
		return <div>
			<header>
				<a href="/">top</a> |&nbsp;
				<a href="/players">players</a>
			</header>
			<main>
				{this.props.content}
			</main>

			<footer>
				...
			</footer>
		</div>
	}
});
```

## Virtual DOM vs DOM
```
// Find the text field via the React ref
var text = React.findDOMNode(this.refs.textInput).value.trim();
```

## touchstonejs

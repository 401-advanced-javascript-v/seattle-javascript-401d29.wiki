
![component lifecircle](https://cdn-images-1.medium.com/max/800/1*U13Mlxz_ktcajaeJCyYkwg.png)

# Mounting
Since class-based components are classes, hence the name, the first method that runs is the `constructor` method. Typically, the constructor is where you would initialize component state.

Next, the component runs the `getDerivedStateFromProps`. 

Now we come to the `render` method which returns your JSX. Now React “mounts” onto the DOM.

Lastly, the `componentDidMount` method runs. Here is where you would do any asynchronous calls to databases or directly manipulate the DOM if you need. Just like that, our component is born.

# Updating
This phase is triggered every time state or props change. Like in mounting, `getDerivedStateFromProps` is called (but no constructor this time!).

Next `shouldComponentUpdate` runs. Here you can compare old props/state with the new set of props/state. You can determine if your component should re-render or not by returning true or false. This can make your web app more efficient by cutting down on extra re-renders. If shouldComponentUpdate returns false, this update cycle ends.

If not, React re-renders and `getSnapshotBeforeUpdate` runs afterward. This method has limited use as well. React then runs `componentDidUpdate`. Like `componentDidMount`, you can use it to make any async calls or manipulate the DOM.

# Unmounting
When you remove a component from the DOM, React runs `componentWillUnmount` right before it gets removed. 
```js
const sourceNode = new ConstantSourceNode(audioContext)
sourceNode.start(audioContext.currentTime + 1)
sourceNode.stop(audioContext.currentTime + 1)

sourceNode.onended = () => {
  // Code to fetch and display image can be written in here
}
```

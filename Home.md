```js
const keywords = [
  {
    keyword: 'lewis hammilton',
    starttime: 10.4
  },
  {
    keyword: 'ferrari',
    starttime: 25
  },
  {
    keyword: 'mercedes',
    starttime: 30.2
  },
  {
    keyword: 'formula 1 championship',
    starttime: 50.5
  }
]

keywords.forEach(keyword => {
  const sourceNode = new ConstantSourceNode(audioContext)
  sourceNode.start(audioContext.currentTime + keyword.startime)
  sourceNode.stop(audioContext.currentTime + keyword.startime)

  sourceNode.onended = () => {
    // Code to fetch and display image can be written in here
  }
})
```

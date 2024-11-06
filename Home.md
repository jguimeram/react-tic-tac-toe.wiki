# First iteration
Basic structure of the files. The squares components get a prop called 'value' that is sent from Board component. This prop is defined from the Board component by hardcoding the value itself on the Square tag instead of using some sort of variable.

```javascript
  <Square value={1}/>
```
# Second iteration

Even though setSquares receives nextSquares as parameter, the actual array is squares since is the one that is defined at the beginning.

```javascript
function Board() {
    const [squares, setSquares] = useState(Array(9).fill(null))

    function handleClick(i) {
      const nextSquares = squares.slice()
      nextSquares[i] = 'X'
      //passing nextSquares as parameter, fill squares parameter
      setSquares(nextSquares)
    }

  return (
    <>
      <div className="board-row">
        <Square value={squares[0]} onClick={()=>handleClick(0)}/>
        <Square value={squares[1]} onClick={()=>handleClick(1)}/>
        <Square value={squares[2]} onClick={()=>handleClick(2)}/>
      </div>
      <div className="board-row">
        <Square value={squares[3]} onClick={()=>handleClick(3)}/>
        <Square value={squares[4]} onClick={()=>handleClick(4)}/>
        <Square value={squares[5]} onClick={()=>handleClick(5)}/>
      </div>
      <div className="board-row">
        <Square value={squares[6]} onClick={()=>handleClick(6)}/>
        <Square value={squares[7]} onClick={()=>handleClick(7)}/>
        <Square value={squares[8]} onClick={()=>handleClick(8)}/>
      </div>
    </>
  );
}
```

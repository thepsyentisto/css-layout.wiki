# CSS Layout

## How to Center Anything with CSS

### 1. Using flex
```
container {
    display : flex;
    justify-content: center;
    align-items: center;
}
```
### 2. Using grid
```
container {
    display : grid;
    place-items: center;
}
```
### 3. Using absolute
```
container {
    display : absolute;
    top: 50%;
    left: 50%;
    transform:translate(-50%,-50%);
}
```
# CSS Layout

## How to Center Anything with CSS

```html
<article class="container">
  <div class="child"></div>
</article>
```


### 1. Using flex
```css
container {
    display : flex;
    justify-content: center;
    align-items: center;

    width: 350px;
    height: 200px;
    outline: dashed 1px black;
}
```
### 2. Using grid
```css
container {
    display : grid;
    place-items: center;

    width: 350px;
    height: 200px;
    outline: dashed 1px black;
}
```
### 3. Using absolute
```css
container {
    display : absolute;
    top: 50%;
    left: 50%;
    transform:translate(-50%,-50%);

    width: 350px;
    height: 200px;
    outline: dashed 1px black;
}
```
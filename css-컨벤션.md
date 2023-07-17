# CSS 컨벤션 

- 그룹에 따라 속성을 정의합니다.
- 엔터로 각 그룹을 구분합니다.
```
[Layout]
display,
visibility,
overflow,
float,
clear,
position,
top,
right,
bottom,
left,
z-index,

[Box]
width,
height,
margin,
margin-top,
margin-right,
margin-bottom,
margin-left,
padding,
padding-top,
padding-right,
padding-bottom,
padding-left,
border,

[Background]
background-color

[Font]
color,
font-style,
font-weight,
font-size,
line-height,
letter-spacing,
text-align,
text-indent,
vertical-align,
white-space
```

## 예
```
// Good
.foo {
  display: block;
  position: absolute;
  top: 20px;
  right: 10px;
  z-index: 1;

  width: 200px;
  height: 120px;
}

// Ok
// order 순서대로 정의하지 않아도 됩니다.
.foo {
  top: 20px;
  position: absolute;
  right: 10px;
  display: block;
  z-index: 1;

  width: 200px;
  height: 120px;
}

// Bad
// 그룹 구분이 잘못되었습니다.
.foo {
  display: block;
  top: 20px;
  right: 10px;
  z-index: 1;
  position: absolute;
  width: 200px;
  height: 120px;
}
```

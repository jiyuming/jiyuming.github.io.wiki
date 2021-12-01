```html
<div id="container">
  <div class="item item-1">1</div>
  <div class="item item-2">2</div>
  <div class="item item-3">3</div>
  <div class="item item-4">4</div>
  <div class="item item-5">5</div>
  <div class="item item-6">6</div>
</div>

#container{
  display: grid;
  grid-template-columns: 33% 22% 22% auto;
  grid-template-rows: 33.33% 33.33% auto;
}

.item {
  font-size: 4em;
  text-align: center;
  border: 1px solid #e5e4e9;
}

.item-1 {
  background-color: #ef342a;
  grid-column-start: 1;
  grid-column-end: 2;
  grid-row-start: 1;
  grid-row-end: 4;
}

.item-2 {
  background-color: #f68f26;
  grid-column-start: 2;
  grid-column-end: 5;
  grid-row-start: 1;
  grid-row-end: 2;
}

.item-3 {
  background-color: #4ba946;
  grid-column-start: 2;
  grid-column-end: 5;
  grid-row-start: 2;
  grid-row-end: 3;
}

.item-4 {
  background-color: #0376c2;
  grid-column-start: 2 ;
  grid-column-end: 3;
  grid-row-start: 3;
  grid-row-end: 4;
}

.item-5 {
  background-color: #c077af;
}

.item-6 {
background-color: #c077bd;
}
```

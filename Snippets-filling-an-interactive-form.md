Waiting for a new option to become available after a click on a form select element:

## HTML

```html
<form>
  <select name="select1" id="select1">
    <option>plop</option>
    <option>foo</option>
  </select>
  <select name="select2" id="select2"></select>
</form>
<script>
  document.getElementById('select1').addEventListener('change', function() {
    setTimeout(function() {
      var option = document.createElement('option');
      option.textContent = 'bar';
      document.getElementById('select2').appendChild(option);
    }, 1000);
  });
</script>
```

## Casper script

```js
var casper = require('casper').create();

casper.start('c3.html', function() {
  this.fill('form', {select1: "foo"});
});

casper.waitForSelector('#select2 option', function() {
  this.fill('form', {select2: "bar"});
});

casper.then(function() {
  require('utils').dump(this.getFormValues('form'));
});

casper.run();
```
## Result

```text
$ casperjs c3.js
{
    "select1": "foo",
    "select2": "bar"
}
```
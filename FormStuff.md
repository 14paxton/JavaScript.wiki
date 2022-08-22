## get form data
```javascript
const data = Object.fromEntries(new FormData(document.forms.requestForm).entries());
  console.log(data)
```

```javascript
document.querySelector('form').addEventListener('submit', (e) => {
  const data = Object.fromEntries(new FormData(e.target).entries());
  console.log(data)
});
```

```javascript
formElem.onformdata = (e) => {
            console.log('formdata fired');
            console.log(e)
            return false
            // modifies the form data
        };

        formElem.addEventListener('submit', (e) => {
            // on form submission, prevent default
            // e.preventDefault();

            // construct a FormData object, which fires the formdata event
            const formData = document.getElementById('requestForm')
            console.log(formData)
            console.log(e.target)

            alert("fuck me")
            // return false
        });
```

```javascript
function handleSubmit(e) {
  e.preventDefault();
  const formData = new FormData(e.target);
  const formProps = Object.fromEntries(formData);
        console.log("submit", formProps)

}

const requestForm = document.getElementById("requestForm"); requestForm.addEventListener("submit", handleSubmit); 

```


```javascript


function myFunction() {
    var elements = document.getElementById("myForm").elements;
    var obj ={};
    for(var i = 0 ; i < elements.length ; i++){
        var item = elements.item(i);
        obj[item.name] = item.value;
    }

    document.getElementById("demo").innerHTML = JSON.stringify(obj);
}
```

```javascript
const formData = new FormData(document.querySelector('form'))
for (var pair of formData.entries()) {
  // console.log(pair[0] + ': ' + pair[1]);
}

$("form").serializeArray()

```
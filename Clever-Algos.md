## Group and object by key and possible subkey
### returns {(key to group by) : [{(secondary key) : (key to group by)}]}
<a href="https://gist.github.com/14paxton/a87f5d47aaf678e89a1dfeffa51b46d9"> groupArrayOfObjectsByKey(Array<Object> , String key, [String key2]) </a>

  
## Union / Enum for JS
### java like enum can be used for pointer type function ex. https://dev.to/avalander/union-types-with-javascript-4emo  
  <a href="https://gist.github.com/14paxton/685637fd8c513c7539a10f66b2386cfe"> Union Example </a> 


## Print separate page from current page
<a href="https://gist.github.com/14paxton/8bf4b0df10a7c4add52c9d4d2da88879"> print pre-defined page </a>

## Script to fill form example
<a href="https://gist.github.com/14paxton/fedc95a9b660e1625373bea6f92e4648"> fill form </a>

## Get All CSS for element and children- returns css string
> https://gist.github.com/14paxton/70018ca1b4b990db4fbf4edfd1907af8

## Create new document and open in new window
https://contest-server.cs.uchicago.edu/ref/JavaScript/developer.mozilla.org/en-US/docs/Web/API/Window/open.html

> https://gist.github.com/14paxton/fb7f33fd6f5fa7a15077b6ebf18fca44

## CREATE STRING FUNCTION TO INSERT WHEN DYNAMICALLY CREATING NEW HTML DOCUMENT
```javascript
var s = doc.createElement('script');
        s.type = 'text/javascript';
        let sum = function(){
            alert('mooo')
        }
        const x = sum.toString()
        var code = `${x}; sum();`
        try {
            s.appendChild(doc.createTextNode(code));
            doc.body.appendChild(s);
        } catch (e) {
            s.text = code;
            doc.body.appendChild(s);
        }
```

## get middle of webpage
```javascript
   const x = window.innerWidth / 2;
        const y = window.innerHeight / 2;

        const eye = document.documentElement
        const { left, top, width, height } = eye.getBoundingClientRect()
        const centerX = left + width / 2
        const centerY = top + height / 2
```


## create an onload function - was using this to insert a string function for a window popup
```javascript
//can use if making string script and inserting via innertext
//i.e. const script = `<script>${insertReadyFunctionString}</script>`
const myOnloadFunction = `()=> console.log("this works")`
export function insertReadyFunctionString() {
    const readyFunction = `function ready(fn) {
            if (document.readyState != 'loading'){
                fn();
            } else {
                document.addEventListener('DOMContentLoaded', fn);
            }
        }

        ready(${myOnloadFunction})`
    return readyFunction;
}
```
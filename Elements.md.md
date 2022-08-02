## create clone
```javascript
function createClone(element, setCSS, width, height) {
    const newElement = element.cloneNode(true)

    const createStyles = new Promise(resolve => {
        if (!setCSS) {
            resolve(true)
        }
        else {
            generateRulesAll(element).then(css => {
                newElement.setAttribute('style', css)
            }).then(resolve)
        }
    })

    createStyles.then(css => {
        if (width) {
            newElement.width = width
            newElement.style.width = `${width}`
        }

        if (height) {
            newElement.height = height
            newElement.style.height = `${height}`
        }
    })

    return newElement
}
```

## create table
```javascript
export const createRow = async (row, index, newBody) => {
    const newRow = newBody.insertRow(index)
    newRow.innerHTML = row.innerHTML
    return newRow
}

export const createTable = async (tableRows, rowIndex, elementsObject, divToAppend, width, height) => {
    if (elementsObject && elementsObject?.body?.nodeName === 'TABLE') {
        const table = elementsObject.body
        const tableId = `table_${rowIndex + 1}`
        const newTable = createClone(table, true, width, height)
        newTable.id = tableId
        newTable.tBodies[0].innerHTML = ''

        const rowPromises = tableRows.map((row, index) => new Promise(resolve => resolve(createRow(row, index, newTable.tBodies[0]))))
        Promise.all(rowPromises).then(resolved => {
            console.log(`rows for table ${tableId} added`)
        })

        const tableWrapper = document.createElement('div')
        tableWrapper.id = `table_wrapper_${rowIndex + 1}`
        if (elementsObject?.header) {
            const newHeader = createClone(elementsObject?.header, false)
            tableWrapper.appendChild(newHeader)
        }

        tableWrapper.appendChild(newTable)
        divToAppend.appendChild(tableWrapper);

        return tableWrapper.id
    }
}
```

## get children
```javascript
export const getChildren = (element) => {
    let childArray = []
    childArray.push(element)

    const children = element?.children;
    if (children) {
        for (let child of children) {
            childArray.push.apply(childArray, getChildren(child))
        }
    }

    return childArray;
}
```

## get unrendered element dimensions
https://gist.github.com/remarkablemark/51ff6d8405d8c023d4aa30c5d0826225

```javascript
function measure(element, parentNode) {
    parentNode = parentNode || window.document.documentElement.lastElementChild;
    element.style.display = 'block';
    element.style.visibility = 'hidden';
    element.style.zIndex = -1;
    parentNode.appendChild(element);
    const {
              clientWidth,
              clientHeight,
              offsetWidth,
              offsetHeight,
              scrollWidth,
              scrollHeight,
          } = element;
    parentNode.removeChild(element);
    return {
        clientWidth,
        clientHeight,
        offsetWidth,
        offsetHeight,
        scrollWidth,
        scrollHeight,
    };
}
```

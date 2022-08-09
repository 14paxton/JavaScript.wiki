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

## dynamically create scripts
```javascript

export const stringBuildPPTX = (tableIdArray) => {
    return `() => {
    const pptx = new PptxGenJS();
    pptx.layout = 'LAYOUT_WIDE';
    const promiseArray = []
    let slideObj = {}

    for (let table of [${tableIdArray.toString()}]) {
        promiseArray.push(new Promise((resolve, reject) => {
            const slideTitle = table.id
            const slideNumber = table.id.split('_').pop()
            createElementToPNGBase64({body: table}, 1304, 696)
                .then((headerSlideObj) => {
                    if (headerSlideObj?.body?.url) {
                        const title = slideTitle
                        const number = slideNumber
                        const slide = pptx.addSlide(number)
                        slide.addImage({data: headerSlideObj?.body?.url, w: '98%', h: '98%', x: 0.2, y: 0.1, sizing: {type: "contain"}});
                        slide._slideNum = Number(number)
                        slide._rId = (Number(number) + 1)
                        slideObj[slideNumber] = slide
                        resolve(slide)
                    }else{reject("no data url , return object:", headerSlideObj)}
                })
        }))
    }

    Promise.all(promiseArray).then(slideArray => {
        console.log("multiple slides created", slideArray)
        pptx.writeFile({fileName: 'table2slides_demo.pptx'});
    })
}`;
}

export function ready(fn) {
    if (document.readyState != 'loading') {
        fn();
    }
    else {
        document.addEventListener('DOMContentLoaded', fn);
    }
}

export function fireReadyScript(stringOnloadScript) {
    return `ready( ${stringOnloadScript});`
}

const whereToAddObject = {head: (documentElement, s) => {documentElement.head.prepend(s)}, body: (documentElement, s) => {documentElement.body.appendChild(s)}}
function addScript(documentElement, functionToAdd, stringElementName) {
    try {
        let s = documentElement.createElement('script');
        s.type = 'text/javascript';
        const stringFunc = functionToAdd.toString()
        let code = `${stringFunc}`
        try {
            s.appendChild(documentElement.createTextNode(code));
            if (Object.hasOwn(whereToAddObject, stringElementName)) {
                whereToAddObject[stringElementName](documentElement, s)
            }
        }
        catch (e) {
            s.text = code;
            if (Object.hasOwn(whereToAddObject, stringElementName)) {
                whereToAddObject[stringElementName](documentElement, s)
            }
        }
    }
    catch (e) {
        console.error("Can not add script to window:")
    }
}

//pass object example {elementToAppend: [array of functions]}
export async function addFunctionsAsScript(documentElement, elementFunctionObject) {
    const promises = []
    for (let [stringElementName, arrayOfFunctions] of Object.entries(elementFunctionObject)) {
        const functionArray = Array.isArray(arrayOfFunctions)
                              ? arrayOfFunctions
                              : [arrayOfFunctions]

        functionArray.forEach(functionToAdd => {
            promises.push(new Promise(resolve => addScript(documentElement, functionToAdd, stringElementName)));

        })
    }

    Promise.all(promises)
}

export async function addScriptsWithSRC(scriptSrcArray, element) {
    const srcArray = Array.isArray(scriptSrcArray)
                     ? scriptSrcArray
                     : [scriptSrcArray]

    return srcArray.map(stringSrc => {
        const script = document.createElement('script');
        script.src = `${stringSrc}`
        if (element) element.head.prepend(script);
        return script
    })
}

```

## clone element to base64 png
```javascript
function svgToDataURL(svg) {
    return Promise.resolve()
                  .then(() => new XMLSerializer().serializeToString(svg))
                  .then(encodeURIComponent)
                  .then((html) => `data:image/svg+xml;charset=utf-8,${html}`)
}

function nodeToDataURL(node, width, height,) {
    return new Promise(resolve => {
        const xmlns = 'http://www.w3.org/2000/svg'

        const foreignObject = document.createElementNS(xmlns, 'foreignObject')
        foreignObject.setAttribute('width', '100%')
        foreignObject.setAttribute('height', '100%')
        foreignObject.setAttribute('x', '0')
        foreignObject.setAttribute('y', '0')
        foreignObject.setAttribute('externalResourcesRequired', 'true')

        const svg = document.createElementNS(xmlns, 'svg')
        svg.setAttribute('width', `${width}`)
        svg.setAttribute('height', `${height}`)
        svg.setAttribute('viewBox', `0 0 ${width} ${height}`)

        svg.appendChild(foreignObject)
        foreignObject.appendChild(node)
        resolve(svgToDataURL(svg))
    })

}

function createImage(url) {
    return new Promise((resolve, reject) => {
        const img = new Image()
        img.onload = () => resolve(img)
        img.onerror = reject
        img.crossOrigin = 'anonymous'
        img.decoding = 'sync'
        img.src = url
    })
}

function buildCanvas(img) {
    return new Promise(resolveCanvas => {
        const canvas = document.createElement('canvas')
        const context = canvas.getContext('2d')
        const canvasHeight = img.height + 50
        const canvasWidth = img.width + 50
        canvas.width = canvasWidth
        canvas.height = canvasHeight
        canvas.style.width = `${canvasWidth}`
        canvas.style.height = `${canvasHeight}`
        context.drawImage(img, 0, 0, canvas.width, canvas.height)

        resolveCanvas(defaultSlideObject(canvas.toDataURL(), canvas.width, canvas.height))
    })
}

//this is similar to how html2canvas and html-to-image libraries work
// take element -> get generated css -> create ans svg(needed to paint canvas element) ->
// use svg to create xml then uri then uri data string -> use data uri to create image element by adding uri to src attribute ->
// create a canvas element inserting/drawing image in -> get dataURL to use
export function createElementToPNGBase64(arrayOfElementObjects, dimensionsObj, addIndividualElementCSS) {
    if (arrayOfElementObjects) {
        return new Promise(resolve => {
            elementsToNewDocument(arrayOfElementObjects, dimensionsObj, addIndividualElementCSS)
                .then(({clonedDocument, width, height, newElementArray}) => nodeToDataURL(clonedDocument.documentElement, width, height))
                .then(createImage)
                .then(buildCanvas)
                .then(resolve)
        })
    }
}

export function cloneNodeToDocument(node, elementToAppend, idToSet, width, height, addIndividualElementCSS) {
    if (node) {
        const w = width
                  ? width
                  : node.scrollWidth
        const h = height
                  ? height
                  : node.scrollHeight
        const newNode = createClone(node, !!addIndividualElementCSS, w, h)
        newNode.id = idToSet
        elementToAppend.appendChild(newNode)
        return newNode
    }
}

//array of element objects example: [{key: element}]
// dimension object key should match element if custom dimension needed
// example: {key:{height: number, width: number}}
export function elementsToNewDocument(arrayOfElementObjects, dimensionsObj, addIndividualElementCSS) {
    return new Promise(resolveNewDocument => {
        const usableArray = Array.isArray(arrayOfElementObjects)
                            ? arrayOfElementObjects
                            : [arrayOfElementObjects]

        const clonedDocument = document.cloneNode(true)
        // documentElement.querySelectorAll("noscript").forEach(el => el.remove())
        const body = clonedDocument.body
        body.innerHTML = ''

        let totalWidth = 0
        let totalHeight = 0

        const clonedElementArray = usableArray.map((elementObj) => {
            const key = Object.keys(elementObj)[0]
            const element = elementObj[key]
            const width = Object.hasOwn(dimensionsObj, key)
                          ? dimensionsObj[key]?.width
                          : element.scrollWidth
            const height = Object.hasOwn(dimensionsObj, key)
                           ? dimensionsObj[key]?.height
                           : element.scrollHeight

            totalWidth = (totalWidth > width)
                         ? totalWidth
                         : width
            totalHeight += height
            cloneNodeToDocument(element, body, key, width, height, addIndividualElementCSS)
        })

        resolveNewDocument({clonedDocument: clonedDocument, width: totalWidth, height: totalHeight, newElementArray: clonedElementArray})
    })
}
```

## CDN or workaround for Content Security Policy

https://content-security-policy.com/
https://web.dev/csp/#source-whitelists
https://stackoverflow.com/questions/31211359/refused-to-load-the-script-because-it-violates-the-following-content-security-po/31219814#31219814

```javascript
export async function add_Dangerous_CSP_MetaTags(scriptSrcArray, documentElement) {
    const srcArray = Array.isArray(scriptSrcArray)
                     ? scriptSrcArray
                     : [scriptSrcArray]

    const contentType = document.createElement('meta');
    contentType.httpEquiv = "content-type"
    contentType.content = "text/html; charset=utf-8 ;"

    return srcArray.map(scriptTagInfoObj => {
        const metaContentSecurityPolicy = document.createElement('meta');
        metaContentSecurityPolicy.httpEquiv = 'Content-Security-Policy'
        metaContentSecurityPolicy.content = `script-src 'self' 'unsafe-inline' 'unsafe-eval' ${scriptTagInfoObj.metaSrcContent} ${scriptTagInfoObj.nonce} ${scriptTagInfoObj.integrity}`

        documentElement.head.prepend(metaContentSecurityPolicy);
        return metaContentSecurityPolicy
    })
}
```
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
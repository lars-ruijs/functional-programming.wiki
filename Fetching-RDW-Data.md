The RDW datasets are available as separate API endpoints. These APIs result in a JSON document. During lessons from Laurens I learned how to load this JSON data into my code. On this data I can then apply functional patters to clean up the data. 

## Fetch data
By using `fetch()` you can retrieve data from an external API. Fetch() will always first return a promise containing the HTTP-status of the given endpoint, if it is able to make a network connection. Then you can convert the response to JSON. This JSON data can then be used as input for the data cleaning functions. A promise needs time to return a result. When the promised result is available, it can be used within the callback of the promise. 

```javascript
function getData(url){
  return  fetch(url);
}
```
Above is the function that accepts an endpoint url as a parameter and then sends a GET request via `fetch()`.
<br><br>

```javascript
const endpointPR = "https://opendata.rdw.nl/resource/6wzd-evwu.json"

function getPR() {
	getData(endpointPR)
	.then(result => {
		return result.json();
	})

	.then(rdwData => {
		console.log(rdwData);
	});
}
```
Above is the code for converting the `fetch()` response to JSON, by using `.json()`. Next, you can use this data response inside the callback. In this example a `console.log()` is done in the callback, which shows the array of objects from the JSON file in the browser console. 
<br><br>
## Async/await and D3
During a lecture by my teacher Laurens, he explained how to use async/await when executing a `fetch()` request. He also showed how D3 has a built-in function that can execute a `fetch()` and then convert the response directly to JSON. When you write an `async` function, the function will always return a promise as a result. So this is a result that takes time to complete. The keyword `await` makes JavaScript wait until that promise is completed and then returns its result. A function in which await is used therefore waits for the result before the function continues. 

```javascript
async function getData(url) {
  const data = await d3.json(url);
  return data;
}
```
In the code above I use the shorthand d3.json() to fetch an endpoint and convert the result to JSON. The function returns the variable 'data' when the data is successfully loaded and converted to JSON. Below, within another async function, I can send a request to the function getData to load the data. Because I use await here, the rest of the code within the function will wait until the data is successfully loaded. 

```javascript
async function makeViz() {
  const prData = await getData(PenREndpoint);
}
```
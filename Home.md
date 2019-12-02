<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>RESIZE OBSERVER</title>
	<style>
	*{
		box-sizing: border-box;
	}
		body{
			margin:0;
			padding:0;
			background: #ecf0f1;
		}
		nav{
			width: 100%;
			position:fixed;
			top:0;
			height:120px;
			background: #bdc3c7;
		}
		ul{
			width: 100%;
			height: 100%;
			margin:0;
			padding:0;
			display: flex;
			flex-direction: row;
			justify-content: space-around;
			font-size: 2.2em;
			font-weight: 700;
			font-family: 'Arial','serif';
			list-style-type: none;
			line-height: 120px;
		}
		li{
			width: calc(100%/4);
			text-align: center;
			border-right: 1px solid #e74c3c;
			border-left: 1px solid #e74c3c;
			border-collapse: collapse;
		}
		div{
			font-size: 4em;
			text-align: center;
			font-weight: 800;
		}
		#div1{
			margin-top:120px;
			width: 100%;
			height:800px;
			background: #95a5a6;
		}
		#div2{
			width: 100%;
			height:1400px;
			background: #2c3e50;
		}
		#div3{
			width: 100%;
			height:400px;
			background: #3498db;
		}
	</style>
</head>
<body>
	<nav>
		<ul>
			<li>Home</li>
			<li>Info</li>
			<li>Services</li>
			<li>Contact</li>
		</ul>
	</nav>
	<div id="div1" data-spy>Div 1
		<input type="text">
		<input type="text">
		<button>OK</button>
		<div id="result">Result:<span></span></div>
	</div>
	<div id="div2" data-spy>Div 2</div>
	<div id="div3" data-spy>Div3</div>
	<script>
	if(window.Worker){
		const myWorker=new Worker('myworker.js');
	let result=document.querySelector('span')
	let input=document.querySelectorAll('input')
	input[0].onchange = function() {
	  myWorker.postMessage([input[0].value, input[1].value]);
	  console.log('Message posted to worker');
	}

	input[1].onchange = function() {
	  myWorker.postMessage([input[0].value, input[1].value]);
	  console.log('Message posted to worker');
	}

	myWorker.onmessage = function(e) {
		result.textContent = e.data;
		console.log('Message received from worker');
	}
}
	else{
		console.log('Your Browser doesn\'t support web worker')
	}
	
	
	</script>
	
</body>
</html>

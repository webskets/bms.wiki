<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link rel="stylesheet" href="pro.css" type="text/css">
    <script src="script.js" type="text/javascript"></script>
    
</head>
<body>
<div id="menu">
    <div id="logo">Port </div>
    <ul id="opt">
        <li id="home">HOME</li>
        <li id="about">ABOUT ME</li>
        <li id="project">PROJECT</li>
        <li id="skill">SKILL</li>
        <li id="contacts">CONTACTS</li> 
    </ul>
    
</div>
<div id="cont"></div>

<div class="matter">
    <img src="" alt="">
    <h1>kbc</h1>
    <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Modi dolores perspiciatis voluptatum. Odio, 
        possimus? Perspiciatis dolorum tempora amet provident? Reprehenderit provident, 
        at praesentium ipsa corporis odio possimus. Nam non ipsa consequuntur quis atque harum illo iusto dicta natus! 
        Deleniti minus est commodi ipsa possimus. Veniam!</p>
    <span>more</span>
</div>
<div class="satter">
    <img src="" alt="">
    <h1>task mangment system app</h1>
    <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Modi dolores perspiciatis voluptatum. Odio, 
        possimus? Perspiciatis dolorum tempora amet provident? Reprehenderit provident, 
        at praesentium ipsa corporis odio possimus. Nam non ipsa consequuntur quis atque harum illo iusto dicta natus! 
        Deleniti minus est commodi ipsa possimus. Veniam!</p>
    <span>more</span>
</div>
<div class="matter">
    <img src="" alt="">
    <h1>e-commercal wesite</h1>
    <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Modi dolores perspiciatis voluptatum. Odio, 
        possimus? Perspiciatis dolorum tempora amet provident? Reprehenderit provident, 
        at praesentium ipsa corporis odio possimus. Nam non ipsa consequuntur quis atque harum illo iusto dicta natus! 
        Deleniti minus est commodi ipsa possimus. Veniam!</p>
    <span></span>
</div>
<div class="satter">
    <img src="" alt="">
    <h1>text editor</h1>
    <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Modi dolores perspiciatis voluptatum. Odio, 
        possimus? Perspiciatis dolorum tempora amet provident? Reprehenderit provident, 
        at praesentium ipsa corporis odio possimus. Nam non ipsa consequuntur quis atque harum illo iusto dicta natus! 
        Deleniti minus est commodi ipsa possimus. Veniam!</p>
    <span></span>
</div>

<div id="futer">
    <ul id="conn">
        <li>A</li>
        <li>B</li>
        <li>C</li>
        <li>D</li>
        <li>E</li>
    </ul>
    <ul id="supp">
        <li>F</li>
        <li>G</li>
        <li>H</li>
        <li>I</li>
        <li>J</li>
    </ul>
    <p id="one">Lorem ipsum dolor sit amet consectetur adipisicing elit. Natus beatae, 
        nobis, aut, animi atque enim blanditiis cum assumenda repellat asperiores at numquam dicta? Itaque dolores 
        saepe nobis accusamus repellendus dolore sapiente aspernatur.</p>
    <p id="two">Lorem ipsum dolor sit amet consectetur adipisicing elit. Ullam fuga quasi blanditiis incidunt nulla repudiandae
         explicabo nemo commodi iusto praesentium iste laboriosam,
          enim hic cumque architecto vitae, eligendi voluptates id.</p>
</div>
    
<!-- Code injected by live-server -->
<script>
	// <![CDATA[  <-- For SVG support
	if ('WebSocket' in window) {
		(function () {
			function refreshCSS() {
				var sheets = [].slice.call(document.getElementsByTagName("link"));
				var head = document.getElementsByTagName("head")[0];
				for (var i = 0; i < sheets.length; ++i) {
					var elem = sheets[i];
					var parent = elem.parentElement || head;
					parent.removeChild(elem);
					var rel = elem.rel;
					if (elem.href && typeof rel != "string" || rel.length == 0 || rel.toLowerCase() == "stylesheet") {
						var url = elem.href.replace(/(&|\?)_cacheOverride=\d+/, '');
						elem.href = url + (url.indexOf('?') >= 0 ? '&' : '?') + '_cacheOverride=' + (new Date().valueOf());
					}
					parent.appendChild(elem);
				}
			}
			var protocol = window.location.protocol === 'http:' ? 'ws://' : 'wss://';
			var address = protocol + window.location.host + window.location.pathname + '/ws';
			var socket = new WebSocket(address);
			socket.onmessage = function (msg) {
				if (msg.data == 'reload') window.location.reload();
				else if (msg.data == 'refreshcss') refreshCSS();
			};
			if (sessionStorage && !sessionStorage.getItem('IsThisFirstTime_Log_From_LiveServer')) {
				console.log('Live reload enabled.');
				sessionStorage.setItem('IsThisFirstTime_Log_From_LiveServer', true);
			}
		})();
	}
	else {
		console.error('Upgrade your browser. This Browser is NOT supported WebSocket for Live-Reloading.');
	}
	// ]]>
</script>
hello

</body>
</html>

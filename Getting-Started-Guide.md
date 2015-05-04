	

<!-- Markup here is based on "Getting Started" page on roscoelabs.com. This is essentially everything that's in that page's body element. For now, I'll just comment out any specific child elements not fit for display/inclusion on the public GitHub wiki. That way, I can keep everything somewhat consistent for usage in both places, at least for the time being. - Pete 

  <ul class="beam navs">
    <li class="fourcolumn"><a href="../index.html"><img src="../img/RLlogos/white400.png" alt="Roscoe Labs logo"></li>
    <li class="threecolumn"><a href="../beams">beams</a></li>
    <li class="threecolumn"><a href="../services">services</a></li>
    <li class="threecolumn"><a href="../about">about</a></li>
    <li class="twocolumn"><a href="../blog">blog</a></li>
    <li>
		
		<script>
  (function() {
    var cx = '018161908375867075555:h4qdiqecrq8';
    var gcse = document.createElement('script');
    gcse.type = 'text/javascript';
    gcse.async = true;
    gcse.src = (document.location.protocol == 'https:' ? 'https:' : 'http:') +
        '//www.google.com/cse/cse.js?cx=' + cx;
    var s = document.getElementsByTagName('script')[0];
    s.parentNode.insertBefore(gcse, s);
  })();
</script>
<gcse:search></gcse:search>
		
		
    </li><!-- End list item with search object... -->

<!--  </ul><!-- End navs -->



<!--  <div class="beam margin-bottom margin-top">
  
    <div class="onecolumn"></div>
    <div class="sixcolumn" id="contents">
		  <h4>Contents</h4>

      <ul>
		  <a href="#features"><li>Features</li></a>
		  <a href="#requirements"><li>Requirements</li></a>
		  <a href="#optional"><li>Optional Add-Ons</li></a>
		  <a href="#server"><li>Server Setup</li></a>
		  <a href="#sitefolder"><li>Using the "Site" Folder</li></a>
		  <a href="#grid"><li>The Ultraresponsive Grid</li></a>
		  <a href="#video"><li>Making Video Responsive</li></a>
		  <a href="#otherdesign"><li>Other Design Matters</li></a>
		  <a href="#analytics"><li>Audience Analytics</li></a>
      </ul>
    </div><!-- End contents-->  
 <!--   <div class="onecolumn"></div>  
    <div class="elevencolumn">
  
  -->
  
     <h2>Getting started with Beams</h2>
     <p>Beams is an open, full-stack framework for building media websites, including news sites, blogs, video apps, et cetera. The current version is 0.2.0, a beta release.</p>
     <p>Roscoe Labs is the lead developer of Beams, which is free to use under MIT License. We encourage and welcome anyone interested in making the software better to contribute to the project on <a href="https://github.com/roscoelabs">GitHub</a> or participate in the <a href="http://bit.ly/1rF4j0G ">Beams Working Group</a>, an email community for discussing the framework.</p>
     <p>This guide covers the basics of implementing Beams v0.2.0 within a new website project. Older versions of Beams are outside the scope of this guide, though documentation and release history for them remains available <a href="https://github.com/roscoelabs/beams/releases">on GitHub</a>.</p>
     
     <hr class="margin-top margin-bottom">
     
     <h4 class="margin-top" id="features">Features</h4>
     <ul>
		 
		 
	   <li><strong>Secure server using Nginx and Node.js.</strong> A simple, fast server script to get your project up and running quickly using HTTPS. A basic website file structure is also included for serving static pages of content.</li>
       <li><strong>Ultraresponsive layout.</strong> Layout is based on a 20-column, 4,000-pixel grid. This allows elegant resizing of elements on any size screen, from a large TV down to a smartphone. Video players are also responsive, including support for embedded players for YouTube, Vimeo, and self-hosted HTML5 video.</li>     
       <li><strong>Default typefaces from Google Fonts.</strong>  We use Merriweather for headlines and Open Sans for pretty much everything else. (Of course, implementers should feel free to change these to something else if your project requires.)</li>       
       <li><strong>jQuery 2.1.3.</strong> The framework's beams-client.js file includes a full, minified copy of this popular JavaScript library so your project can quickly call functions from it.</li>       
     </ul>
     
     <a href="#contents"><p>Back to top ^</p></a>



     <hr class="margin-top margin-bottom">



     <h4 class="margin-top" id="requirements">Requirements</h4>
     <p>To implement Beams, you'll need a computer to use as a server that has the following software installed:</p>
     <ul>
       <li><strong>A valid SSL certificate.</strong>You'll have to buy one of these from a certificate authority like Comodo, DigiCert, etc. Be sure to follow the issuer's install instructions carefully.</li>
       <li><strong>Nginx v1.7.11 or later.</strong>This part of the stack handles HTTPS verification and, if your project calls for it, enhancfed load balancing to handle heavy traffic.</li>
       <li><strong>Node.js 0.10.38 or later.</strong> Popular server-side JavaScript platform that uses Google's V8 engine.</li>
       <li><strong>npm 1.4.28 or later.</strong> The node package manager. Helps add modules that enhance functionality of the stock version of Node.js.</li>
       <li><strong>Express 4.12.3 or later. </strong> Add-on Node.js module for building full-featured Web apps.</li>
       <li><strong>Forever 0.14.1 or later. </strong> Add-on Node.js module that keeps the server running persistently.</li>
       <li><strong>MongoDB v3.0.1 or later.</strong> A document-oriented NoSQL database.</li>
       <li><strong>Mongoskin v1.4.13 or later.</strong> Node.js plugin/driver to aid integration with MongoDB.</li>
     </ul>     
     <p>We'll walk through step-by-step installation of these required Node tools in subsequent sections of this document.</p>
     
     
     <h4 class="margin-top" id="optional">Optional Add-Ons</h4>
     <p>Optionally, installing the following software on your machine may provide additional functionality to your Beams site, though it's not required to get up and running:</p>
     <ul>
       <li><strong>Ubuntu 12.10 or later.</strong> Ubuntu is the <a href="http://www.ubuntu.com">operating system</a> we've tested Beams on, and we run it on our production server for roscoelabs.com as well. (If Ubuntu isn't your cup of tea, no worries. Beams should work fine on other Linux distros, OS X, or Windows as well.)</li> 
       <li><strong>PHP.</strong> A scripting technology compatible with content-management systems like WordPress and Drupal. By default, Beams is built to use Node.js and other JavaScript libraries for scripting, but you can certainly install PHP instead if your project requires it.</a></li>
     </ul>

     <a href="#contents"><p>Back to top ^</p></a>


     <hr class="margin-top margin-bottom">


     <h4 class="margin-top" id="server">Server Setup</h4>
     <p>Of course, the first step is to install Node.js, npm, and Nginx on your machine. There are a number of installation methods documented around the Web, but we'll walk through a couple good ones here briefly.</p> 
     <p>On our Ubuntu test servers, we installed the current versions of both Node and npm in one bundle using the following command. (This command should also work for Unix-based systems like OS X):</p>
     <code>sudo apt-get install nodejs</code>
     <p class="margin-top">If you're running a different OS, or if you prefer to use a desktop download over command line, the current version of Node bundled with npm is available for download via <a href="http://nodejs.org/download/ ">the Node project homepage</a>. Page includes install files for Linux, OS X, and Windows.</p>
     <p class="margin-bottom">Once you've installed Node.js and npm, you'll want to install Express. Command to get the latest version is:</p>
     <code>sudo npm install express</code>
     <p class="margin-bottom margin-top">Now install Forever:</p>
     <code>sudo npm install forever</code>
     <p class="margin-bottom margin-top">Now we're ready to start the Beams server! Navigate via the terminal to the directory where the file beamsserver.js is located and enter the following command:</p>
     <code>forever start beamsserver.js --watch</code>
     <p class="margin-top">That's it. Server should now be running, and you should see a confirmation message in your command line that reads: "Eureka! Server is running at port 80." It should also be watching for file changes, to help on projects where site content is changing frequently.</p>
     <p>After starting, beamsserver.js will serve up any web pages in its sibling folder labeled "site." To speed up page loading, the server uses Express to gzip content and Node's built-in fs module to read photo and video files server-side prior to receiving client requests.</p>
     <p class="margin-top margin-bottom">If you ever need to stop the server, type:</p>
     <code>forever stop beamsserver.js</code>
     <p class="margin-top margin-bottom">To restart: </p>
     <code>forever restart beamsserver.js --watch</code>
    <p class="margin-top margin-bottom">For a fuller list of forever commands, including options to manage logs and so on, type: </p>
    <code>forever --help</code>


     <a href="#contents"><p class="margin-top">Back to top ^</p></a>


     <hr class="margin-top margin-bottom">


     <h4 class="margin-top" id="sitefolder">Using the "Site" Folder</h4>
     
     <p>Once your Beams server is running, it will render the html files in the folder labeled "site" as Web pages, using the CSS, JavaScript and media files in the related subfolders. You can edit your site by adding or changing files in the "site" folder at any time.</p>
     <p>How you access and edit the site folder is outside the scope of this document. At Roscoe Labs, since we're using a cloud-based server on Digital Ocean, we use Secure Transfer Protocol to edit our company site. But you could edit the files locally, if you're using a physical server that you can sit down with, or you could use a third-party CMS like WordPress, Drupal, et cetera.</p>
     <p>In the latter scenario, we'd recommend running your CMS on a separate admin server and using Nginx to output your site's pages on your Beams server.</p>
     <p>A few other additional notes bout the "site" folder:</p>
     <ul>
       <li>It includes a subfolder labeled "rss" to hold RSS feeds for the various parts of your site. For now, these feeds have to be manually maintained, but we plan to automate the updates in future versions of Beams.</li>
       <li>It includes a robots.txt file, in case you want to hid certain files or directories on your site from crawling by search engines. By default, it's blank, but you can manually add filenames or directories as needed.</li>
       <li>To preserve the full functionality of Beams as you add pages, be sure to include everything in the "head" tag of the default "index.html" file on any new pages you create. This will have all the links you need to CSS files, JavaScript libraries, and so on.</li>
       
     </ul>
     
     
     <a href="#contents"><p>Back to top ^</p></a>



     <hr class="margin-top margin-bottom">




     <h4 class="margin-top" id="grid">The Ultraresponsive Grid</h4>

     <p>In the folder site/css, you'll find the files for Beams' responsive layout. It's based on a 20-column, 4,000-pixel grid, with 16-pixel gutters. Total width of the grid is approximately the physical screen size of a 48-inch TV, yet pages will also scale down smoothly using media queries to fit any other size screen right down to smart phone as well.</p>
     <p class="margin-bottom">The basic building block of pages is full-width containers with the class "beams" that act as rows to put several child elements in.</p>
     <p>The "beam" class may be applied to any type of element. Likewise for any child containers, which can have classses of "onecolumn" to "twentycolumn" to specify how many columns each should take up. Total widths of the children should add up to no more than twenty, since that's how wide each beam is as the parent container.</p>
     <p>One caveat, however: Elements with column-based classes ("onecolumn", "twocolumn," and so on) should only be direct children of an element with the "beams" class. Nesting them any deeper in the DOM may cause the design to break.</p>


     <a href="#contents"><p>Back to top ^</p></a>
     
     
     
     
     
     <hr class="margin-top margin-bottom">
     
     
     
     <h4 class="margin-top" id="video">Making Video Responsive</h4>

     <p>The Beams framework can make players for YouTube, Vimeo, or self-hosted HTML5 video resize responsively. To enable this feature for a particular video element on one of your project's pages, just do the following:<p>
		 <ul>
			 <li>Make sure the head element of your page with videos contains links to the Beams files css/beams.css and js/beams-client.js.</li>
			 <li>If your video is an embed from YouTube or Vimeo, add the attribute class="video" to the iframe element code generated by the provider. (You can skip this step if you're using self-hosted video.)</li>
		 </ul>
     <p>That's it. Your videos should now maintain a consistent rectangular 16:9 aspect ratio, like a widescreen television, even as you resize the browser viewport.<p>
     
<!-- 

     <a href="#contents"><p>Back to top ^</p></a>

-->

     <hr class="margin-top margin-bottom">



     <h4 class="margin-top" id="otherdesign">Other Design Matters</h4>
     
     <p>The default stylesheet included with Beams (css/beams.css) is divided into several sections covering the responsive grid, typography, media queries, et cetera</p>
     <p>There are also a few specialized classes to quickly cover certain effects that Web designers frequently use. These can be applied to any element in a project's HTML as a shortcut to get the desired visual effect.</p>
     <p>A complete list of these classes:</p>
     <ul>
		 <li><em>"unpadded"</em> Sets element's padding at zero.</li>
		 <li><em>"padded-top"</em> Adds 30px of padding at the top of the elment.</li>
		 <li><em>"padded-bottom"</em> Adds 30px of padding at the bottom of the element.</li>
		 <li><em>"no-margin"</em> Sets element's margin at zero.</li>
		 <li><em>"margin-top"</em> Adds a 30px margin at top of the element.</li>
		 <li><em>"margin-bottom"</em> Adds a 30px margin at bottom of the element.</li>
		 <li><em>"centered"</em> Centers a child element inside a beam.</li>
     </ul>
     
<!-- 
     <a href="#contents"><p>Back to top ^</p></a>
    --> 

     <hr class="margin-top margin-bottom">


     <h4 class="margin-top" id="analytics">Audience Analytics</h4>

      <p>Most media-rich, content-heavy sites monetize through advertising. That's why we thought it was important to include some sort of analytics integration in Beams.</p>
      <p>Google Analytics was the obvious candidate to start with considering how popular it is around the web.</p>
      <p>The "head" element of the "index.html" file in Beams includes simple boilerplate code to link your site to Google Analytics for tracking. You'll need to customize this code, adding in your account and website ID information.</p> 
      <p  class="margin-bottom">If you wish, you can also set up up custom event trackers for ad clicks or similar events on your site's pages, to get a more granular view of user activity there. The following code illustrates a basic custom event tracker... </p>

	<code>< a href=”” onClick=”_gaq.push(['_trackEvent', 'External Link', 'Twitter Link', 'Follow Us - Words']);”>Follow Us< / a ></code>

    <p class="margin-top margin-bottom">Where the labels used correlate to the following breakdowns in Google Analytics:</p>
    <code class="margin-bottom"><em>Category (required), Action (Required), Label 1 (Optional), Label 2 (Optional, not included in example)</em></code>

     
<!-- 
     <a href="#contents"><p>Back to top ^</p></a>




 <!-- 
   </div><!-- End 14col container-->
<!-- 
  </div> <!-- End beam with main content -->


<!-- 
<hr class="margin-top margin-bottom">

<div class="beam margin-bottom margin-top padded-bottom padded-top footer">


  <div class="ninecolumn padded-bottom">
    <p>All site content (c) Roscoe Labs, 2014-2015. Licensed under <a href="https://creativecommons.org/licenses/by/4.0/">Creative Commons 4.0</a>. </p>
    <p>Beams software (c) Peter McKay, 2014-2015. Licensed under <a href="http://opensource.org/licenses/MIT">MIT License</a>.</p>  
  </div><!-- End 9column container-->
  
<!-- 
  <span class="sixcolumn"></span>
  
  <div class="fivecolumn">

	<h6 class="margin-bottom">Connect</h6>
    <span  class="ghbutton"><a href="https://github.com/roscoelabs"><img src="../img/octocat.png" alt="GitHub logo"></a></span>
    <a href="../rss/everything.xml"><img src="../img/rss.jpg" alt="RSS logo"></a>
    <a href="https://twitter.com/roscoe_labs"><img src="../img/twitter.jpg" alt="Twitter logo"></a>
    <a href="https://facebook.com/roscoelabs"><img src="../img/fb.jpg" alt="Facebook logo"></a>
  </div><!-- End 4column container-->
	
  
 <!-- 

</div><!-- End beam-->

<!-- <style>
	
  #contents {
	  background: #EDEDED;
	  padding: 1em;
	  margin-top: 0.5em;
	  margin-bottom: 0.5em;
	  }
	  
	code {display: block}
	  
</style>

-->


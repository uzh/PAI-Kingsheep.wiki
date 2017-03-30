<div class="printer">
<div class="printer">
<table border="1">
<tbody>
<tr>
<td style="text-align: right;"><strong><strong><strong>Project source:</strong></strong></strong></td>
<td><strong><a href="kingsheep-20170329-2.zip">download</a></strong></td>
</tr>
<tr>
<td style="text-align: right;"><strong><strong><strong>Solution:</strong></strong></strong></td>
<td><strong><a href="javascript:parent.gotonode(89126332835107)">upload&nbsp;jar</a></strong></td>
</tr>
</tbody>
</table>
</div>
<div class="printer">&nbsp;</div>
<h1 class="printer"><span style="font-size: 24px;">Introduction</span></h1>
<div class="content">
<div id="c2749" class="csc-default">
<p class="bodytext">As announced, assignment&nbsp;<strong>A1</strong>&nbsp;consists of 2 parts: a theoretical test (in OLAT, 10 points), and a programming assignment (90 points). The total score for the whole assignment is&nbsp;100 points.&nbsp;</p>
<blockquote>
<p class="bodytext"><strong>Important:&nbsp;</strong><em>&nbsp;Solutions to theoretical and programming assignments have to be</em><em>&nbsp;sent before 23:59 of the due date</em><em>.</em>&nbsp;</p>
</blockquote>
<p class="bodytext">&nbsp;</p>
<hr />
<h1>Part 1: Theoretical Test (10%)</h1>
<p><span style="font-size: 20.0004px; font-weight: bold;">&nbsp;</span></p>
</div>
<div id="c2746" class="csc-default">
<div class="csc-header csc-header-n3">
<p>You have 3 attempts for the test. Your final score will be the points from&nbsp;your best attempt.&nbsp;The exercises are&nbsp;a good training for the final exam.&nbsp;The test&nbsp;contains exercises from the following topics:</p>
<ul>
<li>Search</li>
<li>Adversary search</li>
<li>Constraint Satisfaction Problems</li>
</ul>
<p>The maximum score you can get in the test is 10 points. The Test will become available on <strong>March 7, 2017</strong>,<strong> 16:00</strong> after the tutorial session.</p>
</div>
</div>
<div id="c2742" class="csc-default">
<div class="csc-header csc-header-n7">
<h1>Part 2: Programming a Kingsheep Agent (90%)</h1>
<p>In the figure&nbsp;below, you can see how the GUI of the game looks like.<br />Each&nbsp;game is played by two players (P1 and P2) &nbsp;that play against each other. A&nbsp;player has&nbsp;to operate two agents: the sheep and the wolf.<br />The wolf's objective is to sabotage the other player, by removing&nbsp;food items and trying to catch the opposite player's&nbsp;sheep. The sheep's objective is to score as many points as possible by eating food items.</p>
<p><img src="1_1.png" class="b_float_left_clear" width="912" height="720" caption="false" /><em>A screenshot of a game in progress.</em></p>
<h2>Rules and Objective of the Game</h2>
<p><strong>Rules:<br /></strong><span style="line-height: 1.5em;">Both, the wolf and the sheep have 4 options for each call:</span></p>
<ol>
<li>move = Move.UP;&nbsp;</li>
<li>move = Move.DOWN;</li>
<li>move = Move.LEFT;</li>
<li>move = Move.RIGHT;</li>
<li>move = Move.WAIT;</li>
</ol>
<p><span style="line-height: 1.5em;">The wolf is allowed to make&nbsp;a step, for every 2nd step of the sheep.<br />In other words the sheep can move twice as fast as the wolf.&nbsp;</span></p>
<ul>
<li>Wolfs can not step on squares&nbsp;occupied by the opponents wolf (wolfs block each other).</li>
<li>Wolfs can not step on squares occupied by the sheep of the same&nbsp;player .</li>
<li>Sheep&nbsp;can not step on squares occupied by the wolf&nbsp;of the same&nbsp;player.</li>
<li>Sheep&nbsp;can not step on squares occupied by the opposite sheep.</li>
<li>Neither the sheep nor the wolf, can enter a square with a fence on.</li>
<li>Neither the sheep nor the wolf, can step on a square outside the map. Imagine the&nbsp;map&nbsp;is surrounded by fences.</li>
<li>If the sheep steps on a food object, the food object is consumed (removed from the map)&nbsp;and a score is awarded.</li>
<li>If the wolf steps on a food object, the food object gets&nbsp;removed but <span style="color: #ff0000;">no score</span> is awarded.</li>
</ul>
<p>Each game lasts for a maximum&nbsp;of 100 turns or unless&nbsp;a sheep gets caught by the wolf, then the game ends immediately.<br />If the wolf of player1 catches&nbsp;the sheep of player2 the game ends&nbsp;immediately and player1 wins and is awarded<span style="color: #ff0000;">&nbsp;all the points <span style="color: #000000;">for the current run</span></span>.</p>
<p><span style="line-height: 1.5em;"><strong>Objectives:</strong><br /></span><span style="line-height: 1.5em;">For the sheep:<br /></span></p>
<ul>
<li>Avoid the&nbsp;wolf of the opposite player.</li>
<li><span style="line-height: 1.5em;">Maximize&nbsp;points, by consuming&nbsp;as many food objects as possible.</span>
<ul>
<li><span style="line-height: 1.5em;">The rhubarb object gives you <strong>five</strong> score&nbsp;points</span></li>
<li><span style="line-height: 1.5em;">The grass object gives you <strong>one</strong> score&nbsp;point</span></li>
</ul>
</li>
</ul>
<span style="line-height: 18px;">For the wolf:<br /></span>
<ul>
<li>Catch&nbsp;the other player's sheep.</li>
<li>Remove&nbsp;food objects to sabotage the other player.</li>
<li>Block the other wolf.</li>
</ul>
<p>&nbsp;</p>
<h2>Project Setup</h2>
<p><strong>Install your Development Environment</strong></p>
<p>You will need at least Java Development Kit (JDK) <strong>version 8</strong>&nbsp;for this assigment.&nbsp;If you need help installing it on your computer, start here:&nbsp;<a href="https://docs.oracle.com/javase/8/docs/technotes/guides/install/install_overview.html">https://docs.oracle.com/javase/8/docs/technotes/guides/install/install_overview.html</a></p>
<p>You can use any&nbsp;Java development environment you desire.</p>
<p><span style="line-height: 1.5em;">We&nbsp;recommend IntelliJ IDEA by JetBrains. You can download the free Community</span><span style="line-height: 1.5em;">&nbsp;edition from here: <a href="https://www.jetbrains.com/idea/download/" target="_blank">https://www.jetbrains.com/idea/download/</a>. An installation guide can be found here:&nbsp;<a href="https://www.jetbrains.com/help/idea/2016.3/installing-and-launching.html">https://www.jetbrains.com/help/idea/2016.3/installing-and-launching.html</a></span></p>
<p><span style="line-height: 1.5em;">(The Ultimate edition&nbsp;is not necessary but if you like IDEA, you can obtain a student license for free. More details here: <a href="https://www.jetbrains.com/student/">https://www.jetbrains.com/student/</a>)</span></p>
<p><span style="line-height: 1.5em;"><strong>Set up&nbsp;an IntelliJ project with the assignment source code</strong><br /></span></p>
<ul>
<li><span style="line-height: 1.5em;">First, download the <a href="kingsheep-20170329-2.zip">sources</a>&nbsp;(kingsheep-20170329-2.zip)</span><span style="line-height: 1.5em;">, unpack the downloaded file. </span></li>
<ul>
<li><span style="line-height: 1.5em;">You should now have a directory called "kingsheep".</span></li>
<li><span style="line-height: 1.5em;">Move the entire directory to your workspace.&nbsp;If the&nbsp;</span>workspace is located at&nbsp;"/home/kama/IdeaProjects", then the unpacked directory should be "/home/kama/IdeaProjects/kingsheep".</li>
<li>At "/home/kama/IdeaProjects/kingsheep/" you will&nbsp;find the "gfx" and the "kingsheep" subdirectories as well as a file called "test.map".</li>
</ul>
<li><span style="line-height: 1.5em;">Launch&nbsp;IntelliJ, click on&nbsp;"Import Project" and select&nbsp;your source folder (i.e. "/home/kama/IdeaProjects/kingsheep") and click on "open".</span></li>
<li><span style="line-height: 1.5em;">In the following dialog choose "Create project from existing sources" and click "Next".</span></li>
<li><span style="line-height: 1.5em;">Now, you can choose a project name (i.e. "kingsheep") and check that the the project location is&nbsp;correct (i.e. "/home/kama/IdeaProjects/kingsheep")</span></li>
<li><span style="line-height: 1.5em;">Next IntelliJ wants you to select the source directories. Make sure it is the downloaded&nbsp;root directory in your workspace (i.e. "/home/kama/IdeaProjects/kingsheep"). Tehn&nbsp;click "Next".</span></li>
<li><span style="line-height: 1.5em;">On the next dialog no libraries should have been found. This is ok. Click "Next".</span></li>
<li><span style="line-height: 1.5em;">Accept the default module structure on the following dialog by&nbsp;clicking "Next".</span></li>
<li><span style="line-height: 1.5em;">If multiple Java Development Kits (JDK) are found on your computer, IntelliJ may&nbsp;ask you to select one.&nbsp;Choose any that is at least Java version 8.</span></li>
<li><span style="line-height: 1.5em;">Click "Finish" and give IDEA a few seconds to index the project.</span></li>
</ul>
<p>If everything worked for you, your project should look something like in the following image (new versions of IDEA may look slightly different).</p>
<p>If you have probelms setting up the project we ask you to use&nbsp;your&nbsp;favorite search engine (i.e. Google) to search for a solution&nbsp;or to ask your collegues for help before contacting the teaching staff.</p>
<p><img src="1_2.png" alt="" class="b_float_left" width="1081" height="605" /></p>
<p></p>
<p></p>
<p></p>
<p></p>
<p></p>
<p><strong>Prepare your&nbsp;code.</strong></p>
<p><span style="line-height: 1.5em;">In the following screenshot, you can see that there is a java package called "uzh_shortname". <br />You have to rename this package to reflect your actual <a href="http://www.id.uzh.ch/de/dl/admin/shortname.html" target="_blank">UZH short name</a>. Make sure all&nbsp;package declarations&nbsp;in the Java source files are&nbsp;updated as well. This can be done automatically in IDEA when selecting the "uzh_shortname" package and&nbsp;then choosing Refactor - Rename.<br /></span></p>
<p><span style="line-height: 1.5em;">Inside the UzhShortNameCreature class you have to&nbsp;change the return value of the public String getNickname()&nbsp;method, to a nickname of your choosing.<br />This name&nbsp;will be used for the ranking. Do not use a name that is associated with&nbsp;your real name if you wish your ranking&nbsp;to remain&nbsp;anonymous to your classmates.</span></p>
<p><span style="color: #ff0000;"><strong><span style="line-height: 1.5em;">All</span></strong><span style="line-height: 1.5em;"><strong>&nbsp;your work, has to be in the&nbsp;folder/package labelled with&nbsp;your UZH short name.&nbsp;</strong></span></span><span style="color: #ff0000;"><span style="line-height: 1.5em;"><span style="color: #000000;">All work submitted has to be done by you. It is <span style="color: #ff0000;">not</span> allowed to use <strong>any code</strong> which has not been written by yourself.</span></span></span></p>
<p><img src="1_3.png" alt="" class="b_float_left" width="1081" /></p>
<p><span style="line-height: 1.5em;"><strong>Add a Run Configuration</strong></span></p>
<p><span style="line-height: 1.5em;">Open the file KingSheep.java (in the kingsheep package) and choose: </span></p>
<p><span style="line-height: 1.5em;">Run -&gt; Run... -&gt; 2: Kingsheep</span><span style="line-height: 1.5em;"><br />This creates a new run configuration. The application gets started (the first run may take a few seconds because IDEA needs to compile the entire project). You will see that the application exists with the a message&nbsp;"usage: KingSheep map ai1 ai2". We&nbsp;need to add the correct arguments to the run configuration.<br />Go to: Run -&gt; Edit configurations... -&gt; Application -&gt; KingSheep and add "test.map greedy &lt;uzh_shortname&gt;" to the configuration file in the field "Program arguments". Replace&nbsp;&lt;uzh_shortname&gt; with the UZH shortname you&nbsp;renamed the uzh_shortname package to (should be your real UZH short name). Click "Ok".<br /></span><span style="line-height: 1.5em;">If you run (choose Run -&gt; Run 'KingSheep') kingsheep with these arguments, the agent "greedy" (Player 1) will play against &lt;uzh_shortname&gt; (Player 2) on the test.map. You should see the game GUI appear and the game should start automatically. It should look like the in the first picture on this page.&nbsp;</span></p>
<p><span style="line-height: 1.5em;">Your task is to develop an&nbsp;agent. We recommend you to implement various versions and test&nbsp;them against each other. That way, you see which&nbsp;agent performs best.</span></p>
<p><span style="line-height: 1.5em;"><strong>Various Kings Sheep Maps</strong></span></p>
<p><span style="line-height: 1.5em;">You can create different maps&nbsp;. To do this, copy test.map and edit the new file in a text editor.<br />The map consists of 15x19 squares and each square can contain one of four elements. Represented by the following symbols.</span></p>
<ol>
<li><span style="line-height: 1.5em;">Empty "."</span></li>
<li><span style="line-height: 1.5em;">Grass "g"</span></li>
<li><span style="line-height: 1.5em;">Rhubarb "r"</span></li>
<li><span style="line-height: 1.5em;">Fence "#"</span></li>
</ol>
<p>The start position of the players are represented by the digits:</p>
<ul>
<li>1 (Sheep player 1)</li>
<li>2&nbsp;(Wolf player 1)</li>
<li>3&nbsp;(Sheep player 2)</li>
<li>4&nbsp;(Wolf player 2)</li>
</ul>
<p><span style="line-height: 1.5em;">Change the symbols as you wish. You can not change the size of the map.<br /><span style="color: #ff0000;"><span style="color: #000000;">All maps should have&nbsp;symbols distributed symmetrically.<br />Change the name of your map argument in your run configuration, to run the agents on your custom&nbsp;map.<br />Feel free to share your maps on&nbsp;the forum.&nbsp;</span></span></span></p>
<p><span style="line-height: 1.5em;"><span style="color: #ff0000;"><span style="color: #000000;">The maps used for the evaluation, will <span style="color: #ff0000;">not</span> be published, but they will stick to this&nbsp;restriction.</span></span></span></p>
<p><strong>Write your first KingSheep-Agent</strong></p>
<p>Open the Sheep.java and the Wolf.java file inside&nbsp;the&nbsp;&lt;uzh_shortname&gt; package.<br />The main routine will repeatedly call the method "think(Type map[][])" for the corresponding class when an action is required. The think methods should set the "move" variable to one of the following actions:</p>
<ul>
<li>move = Move.UP;&nbsp;</li>
<li>move = Move.DOWN;</li>
<li>move = Move.LEFT;</li>
<li>move = Move.RIGHT;</li>
<li>move = Move.WAIT;</li>
</ul>
<p>This action should be based on the the&nbsp;map[][] argument.<br />The map[][] is indexed&nbsp;by map[y][x]. Where x represents the rows and y the columns.</p>
<p>We recommend that you to build a search tree. Based on that search tree your implementation should assign a suited&nbsp;action.<br /><span style="line-height: 1.5em;">Feel free to add as many new methods and classes as you wish. </span><span style="color: #ff0000;">But make sure they are within your uzh_shortname package.&nbsp;<br /></span><span style="line-height: 1.5em;">You are allowed to use the standard Java library but <span style="color: #ff0000;">no external library or code</span>.</span></p>
<div class="content">
<div id="c2753" class="csc-default">
<div class="csc-header csc-header-n3">
<h2>Submitting Your Solution</h2>
<p>Your submission consists of&nbsp;a .zip-file containing your uzh_shortname package/directory&nbsp;with all the&nbsp;<span style="color: #ff0000;">.java</span>&nbsp;files in this package.<br />If your source code is not contained, does not compile&nbsp;or does not run, <span style="color: #ff0000;">we will <strong>not</strong> be able to award&nbsp;you any points.<br /><span style="color: #000000;">Please make sure you submit everything needed.</span></span></p>
<blockquote>
<p class="bodytext"><strong>Submission format</strong>:&nbsp;The ZIP file must follow the following naming convention:&nbsp;</p>
</blockquote>
<p class="bodytext"><strong>{UZH_shortname}_a1.zip</strong>&nbsp;(i.e.,&nbsp;<em>nifisch_a1.zip</em>), all characters lowercase.</p>
<p class="bodytext">The ZIP has to be submitted until <strong>April 4, 2017,&nbsp;23:59</strong>, using the naming conventions specified above!.</p>
<h2>Grading</h2>
<p class="bodytext">The assignment sources come with two agents:</p>
<ul>
<li><span style="line-height: 1.5em;">awesome</span></li>
<li><span style="line-height: 1.5em;">greedy</span></li>
</ul>
<span style="line-height: 1.5em;">We will run your agent, against these two agents on <strong>different</strong> maps. If your agent wins in all runs you will get 50% of the points.</span>
<p class="bodytext">For the remaining&nbsp;50% you need to perform well against the agents of your classmates. Each agent will compete against all other agents.<br />Each game your agent participates in will distribute 1.0 point amongst the participants.</p>
<ul>
<li><span style="line-height: 1.5em;">0.1 points are awarded to the winner. If nobody wins, this 0.1 points are split relative to the food items consumed.</span></li>
<li><span style="line-height: 1.5em;">0.9 points are awared relative to the food items consumed as compared to your opponent (see example below).</span></li>
</ul>
<p>In case of&nbsp;a tie after 100 turns, each agent gets 0.5 points.<br /><strong>If a sheep gets eaten</strong>, the player who eats the other sheep gets the <strong>full 1.0 point</strong>. The player of the eaten sheep gets <strong>zero points</strong>.&nbsp;<br />(Note: not getting eaten by the wolf is not that hard, because the sheep can move twice as fast.)&nbsp;</p>
<p><strong>Example:</strong></p>
<p>When there was a winner:<br />Agent A wins and scores 30 food points = 0.1 + (0.9 * 30/(26+30)) = 0,582142857<br /><span style="line-height: 1.5em;">Agent B loses and scores 26 food points &nbsp;= 0 + (0.9 * 26/(26+30))&nbsp;=&nbsp;0,417857143</span></p>
<p><span style="line-height: 1.5em;"><br />We calculate your grade from the points achieved&nbsp;to your agent over all&nbsp;runs plus the points received from the runs against the provided awesome and the greedy agent.<br /></span><span style="line-height: 1.5em;">The total points of the best performing agent will act as the maximum points on a&nbsp;linear grading scale.</span></p>
<p><span style="line-height: 1.5em;">Your will be calculated as follows: <br />(grade from run against greedy and awesome [min 1, max 3.5] ) + (your total points from the runs against your class mates) / (points of the best agent)*2.5&nbsp;[min 0, max 2.5]</span></p>
</div>
</div>
</div>
</div>
</div>
</div>
</div>
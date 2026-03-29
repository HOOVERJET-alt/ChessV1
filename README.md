</head>
<body>

<div class="container">
<h1><span class="icon"></span>Java Console Chess</h1>
<p>A minimalist, object-oriented chess engine designed for the command line. This project focuses on clean data structures and the fundamental principles of Java development.</p>

<h2>Features</h2>
<ul>
    <li><strong>2D Array Backend:</strong> Uses a <code>Piece[8][8]</code> matrix to manage the board state efficiently.</li>
    <li><strong>OOP Architecture:</strong> Implements a robust class hierarchy with an abstract <code>Piece</code> base class and specific subclasses for every chess figure.</li>
    <li><strong>Automated Setup:</strong> The <code>standardSetup()</code> method programmatically initializes the board with the correct starting positions.</li>
    <li><strong>Session Tracking:</strong> Built-in <code>gamecounter</code> and <code>score</code> management within the <code>GameStructure</code> class.</li>
</ul>

<h2>Project Structure</h2>
<ul>
    <li><strong><code>Main.java</code>:</strong> The entry point of the application. Handles the game loop and initialization.</li>
    <li><strong><code>GameStructure.java</code>:</strong> The engine's core. Manages the 2D array, piece movement, and board state.</li>
    <li><strong><code>Piece.java</code>:</strong> The abstract parent class defining color and basic properties.</li>
    <li><strong>Figure Classes:</strong> Specialized classes (e.g., <code>Pawn</code>, <code>Knight</code>, <code>Rook</code>) that inherit from <code>Piece</code>.</li>
</ul>

<h2>Key Concepts Learned</h2>
<p>This project served as a deep dive into several core programming topics:</p>
<ul>
    <li>Manipulation of <strong>Multi-dimensional Arrays</strong>.</li>
    <li>Implementation of <strong>Inheritance</strong> and <strong>Polymorphism</strong>.</li>
    <li>Managing object references and memory within a grid-based system.</li>
</ul>

<hr style="margin: 40px 0; border: 0; border-top: 1px solid #eaecef;">
<p style="font-size: 0.8em; color: #6a737d;">Developed as a Java programming exercise. Feel free to use this code as you like.</p>
</div>

</body>
</html>

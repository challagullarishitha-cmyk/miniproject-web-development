<html>
<head>
    <title>Innovate Startup</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background-color: #f4f3ff;
        }

        header {
            background: white;
            padding: 20px 8%;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        header h2 {
            color: #6c35d5;
        }

        nav a {
            text-decoration: none;
            color: #333;
            margin: 15px;
            font-weight: bold;
            cursor: pointer;
        }

        nav a:hover {
            color: #6c35d5;
        }

        /* Hide all pages */
        .page {
            display: none;
        }

        /* Show selected page */
        .active {
            display: block;
        }

        .hero {
            background: linear-gradient(120deg, #6c35d5, #a855f7);
            color: white;
            text-align: center;
            padding: 100px 20px;
        }

        .hero h1 {
            font-size: 45px;
            margin-bottom: 20px;
        }

        .hero p {
            font-size: 18px;
            margin-bottom: 30px;
        }

        .hero button {
            background-color: white;
            color: #6c35d5;
            border: none;
            padding: 14px 30px;
            border-radius: 25px;
            font-size: 16px;
            cursor: pointer;
        }

        .about {
            text-align: center;
            padding: 50px 20px;
        }

        .about h2 {
            color: #6c35d5;
            margin-bottom: 15px;
        }

        .features {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 25px;
            padding: 50px 30px;
        }

        .card {
            background: white;
            width: 280px;
            padding: 30px;
            text-align: center;
            border-radius: 15px;
            box-shadow: 0 4px 12px #ccc;
        }

        .card h3 {
            color: #6c35d5;
            margin-bottom: 15px;
        }

        .card p {
            color: #555;
            line-height: 1.6;
        }

        .contact {
            background-color: #e9ddff;
            text-align: center;
            padding: 50px 20px;
        }

        .contact h2 {
            color: #6c35d5;
            margin-bottom: 15px;
        }

        .contact button {
            background-color: #6c35d5;
            color: white;
            border: none;
            padding: 12px 25px;
            margin-top: 20px;
            border-radius: 8px;
            cursor: pointer;
        }

        footer {
            background-color: #24113f;
            color: white;
            text-align: center;
            padding: 20px;
        }

        @media (max-width: 600px) {
            header {
                flex-direction: column;
                gap: 15px;
            }

            nav a {
                display: inline-block;
                margin: 8px;
            }

            .hero h1 {
                font-size: 30px;
            }

            .features {
                flex-direction: column;
                align-items: center;
            }

            .card {
                width: 100%;
                max-width: 350px;
            }
        }

    </style>
</head>

<body>

    <!-- Header -->
    <header>
        <h2>INNOVATE</h2>

        <nav>
            <a onclick="showPage('home')">Home</a>
            <a onclick="showPage('about')">About</a>
            <a onclick="showPage('features')">Features</a>
            <a onclick="showPage('contact')">Contact</a>
        </nav>
    </header>


    <!-- HOME PAGE -->
    <div id="home" class="page active">

        <section class="hero">
            <h1>Build Your Future With Us</h1>

            <p>
                We create innovative digital solutions
                to make your business successful.
            </p>

            <button onclick="showPage('about')">
                Get Started
            </button>
        </section>

    </div>


    <!-- ABOUT PAGE -->
    <div id="about" class="page">

        <section class="about">
            <h2>About Our Startup</h2>

            <p>
                Innovate is a technology startup focused on
                providing smart, creative and modern solutions
                for businesses and customers.
            </p>

            <p>
                Our mission is to develop innovative ideas
                and provide the best digital services.
            </p>
        </section>

    </div>


    <!-- FEATURES PAGE -->
    <div id="features" class="page">

        <section class="features">

            <div class="card">
                <h3>Innovation</h3>

                <p>
                    We develop creative ideas and
                    modern technologies.
                </p>
            </div>

            <div class="card">
                <h3>Technology</h3>

                <p>
                    We use advanced technology to
                    improve business performance.
                </p>
            </div>

            <div class="card">
                <h3>Support</h3>

                <p>
                    We provide excellent customer
                    support and services.
                </p>
            </div>

        </section>

    </div>


    <!-- CONTACT PAGE -->
    <div id="contact" class="page">

        <section class="contact">
            <h2>Let's Work Together</h2>

            <p>
                Have an idea? Contact us and
                start your journey with Innovate.
            </p>

            <p>Email: innovate@gmail.com</p>

            <p>Phone: 9876543210</p>

            <button onclick="alert('Thank you for contacting us!')">
                Contact Us
            </button>
        </section>

    </div>


    <!-- Footer -->
    <footer>
        <p>
            &copy; 2026 Innovate Startup.
            All Rights Reserved.
        </p>
    </footer>


    <!-- JavaScript -->
    <script>

        function showPage(pageName) {

            // Get all pages
            let pages = document.querySelectorAll(".page");

            // Hide all pages
            pages.forEach(function(page) {
                page.classList.remove("active");
            });

            // Display selected page
            document.getElementById(pageName)
                    .classList.add("active");

        }

    </script>

</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Sudharsana’s Book Shop</title>
  <style>
    body { font-family: Arial, sans-serif; margin: 0; background: #f8f8f8; }
    header { background: #4b0082; color: white; padding: 20px; text-align: center; }
    nav { background: #eee; padding: 10px; text-align: center; position: sticky; top: 0; z-index: 10; }
    nav a { margin: 0 15px; text-decoration: none; color: #4b0082; font-weight: bold; }
    nav a:hover { text-decoration: underline; }

    section { padding: 30px 20px; text-align: center; }
    .book-container { display: flex; flex-wrap: wrap; justify-content: center; gap: 20px; margin-top: 20px; }
    .book { background: white; width: 200px; border-radius: 10px; box-shadow: 0 2px 5px rgba(0,0,0,0.1); text-align: center; padding: 10px; }
    .book img { width: 100%; border-radius: 10px; }
    button { background: #4b0082; color: white; border: none; padding: 8px 12px; border-radius: 5px; cursor: pointer; margin-top: 10px; }
    button:hover { background: #6a0dad; }

    form { max-width: 400px; margin: 20px auto; background: white; padding: 20px; border-radius: 10px; box-shadow: 0 2px 5px rgba(0,0,0,0.1); }
    input, textarea { width: 100%; padding: 10px; margin: 10px 0; border-radius: 5px; border: 1px solid #ccc; }
    form button { width: 100%; }

    footer { background: #4b0082; color: white; text-align: center; padding: 15px; margin-top: 30px; }
  </style>
</head>
<body>

  <header>
    <h1>📚 Sudharsana’s Book Shop</h1>
    <p>Discover. Learn. Imagine.</p>
  </header>

  <nav>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#contact">Contact</a>
  </nav>

  <!-- 🏠 HOME SECTION -->
  <section id="home">
    <h2>Our Popular Books</h2>
    <div class="book-container" id="bookList"></div>
  </section>

  <!-- 📖 ABOUT SECTION -->
  <section id="about" style="background:#fafafa;">
    <h2>About Sudharsana’s Book Shop</h2>
    <p>Welcome to <strong>Sudharsana’s Book Shop</strong> — where stories come to life!</p>
    <p>We are passionate about sharing knowledge and imagination through books.  
    Our shelves are filled with novels, self-help guides, biographies, and educational books.</p>
    <p>Founded in <b>2025</b>, our mission is to make reading accessible, fun, and inspiring for everyone 📚✨</p>
  </section>

  <!-- ✉️ CONTACT SECTION -->
  <section id="contact">
    <h2>Contact Us</h2>
    <form onsubmit="sendMessage(event)">
      <input type="text" placeholder="Your Name" required>
      <input type="email" placeholder="Your Email" required>
      <textarea rows="4" placeholder="Your Message..." required></textarea>
      <button type="submit">Send Message</button>
    </form>
  </section>

  <footer>
    <p>© 2025 Sudharsana’s Book Shop | All Rights Reserved</p>
  </footer>

  <script>
    // Book Data
    const books = [
      { title: "Harry Potter", price: 499, image: "https://m.media-amazon.com/images/I/81iqZ2HHD-L.jpg" },
      { title: "The Alchemist", price: 299, image: "https://m.media-amazon.com/images/I/71aFt4+OTOL.jpg" },
      { title: "Atomic Habits", price: 399, image: "https://m.media-amazon.com/images/I/91bYsX41DVL.jpg" },
      { title: "Wings of Fire", price: 250, image: "https://m.media-amazon.com/images/I/81drfTT9ZfL.jpg" }
    ];

    // Display Books
    const bookList = document.getElementById("bookList");
    books.forEach(book => {
      const div = document.createElement("div");
      div.classList.add("book");
      div.innerHTML = `
        <img src="${book.image}" alt="${book.title}">
        <h3>${book.title}</h3>
        <p>₹${book.price}</p>
        <button>Add to Cart</button>
      `;
      bookList.appendChild(div);
    });

    // Contact Form Message
    function sendMessage(e) {
      e.preventDefault();
      alert("Thank you! Your message has been sent successfully. 📩");
    }
  </script>

</body>
</html>

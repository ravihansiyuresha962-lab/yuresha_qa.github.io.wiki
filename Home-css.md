body {
  margin: 0;
  font-family: Arial;
  background: #0f172a;
  color: white;
}

section {
  padding: 80px;
  text-align: center;
}

#home {
  height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  animation: fadeIn 1.5s ease-in-out;
}

h1 {
  font-size: 40px;
  text-shadow: 0 0 10px #00f7ff;
}

h2 {
  margin-top: 10px;
}

.card {
  background: #1e293b;
  padding: 20px;
  margin: 20px auto;
  width: 250px;
  border-radius: 10px;
  transition: 0.3s;
}

.card:hover {
  transform: translateY(-10px);
  box-shadow: 0 10px 25px rgba(0,0,0,0.5);
}

html {
  scroll-behavior: smooth;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
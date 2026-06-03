# Full-stack-p2
Decode labs

const express = require("express");
const app = express();

app.use(express.json());

let users = [
  {
    id: 1,
    name: "Sai Thanuj",
    email: "thanuj@gmail.com"
  }
];

// GET ALL USERS
app.get("/users", (req, res) => {
  res.status(200).json(users);
});

// GET USER BY ID
app.get("/users/:id", (req, res) => {

  const user = users.find(u => u.id == req.params.id);

  if (!user) {
    return res.status(404).json({
      message: "User not found"
    });
  }

  res.status(200).json(user);
});

// CREATE USER (POST)
app.post("/users", (req, res) => {

  const { name, email } = req.body;

  if (!name || !email) {
    return res.status(400).json({
      message: "Name and Email are required"
    });
  }

  const newUser = {
    id: users.length + 1,
    name,
    email
  };

  users.push(newUser);

  res.status(201).json({
    message: "User created successfully",
    data: newUser
  });
});

// UPDATE USER (PUT)
app.put("/users/:id", (req, res) => {

  const user = users.find(u => u.id == req.params.id);

  if (!user) {
    return res.status(404).json({
      message: "User not found"
    });
  }

  user.name = req.body.name || user.name;
  user.email = req.body.email || user.email;

  res.status(200).json({
    message: "User updated successfully",
    data: user
  });
});

// DELETE USER
app.delete("/users/:id", (req, res) => {

  const index = users.findIndex(u => u.id == req.params.id);

  if (index === -1) {
    return res.status(404).json({
      message: "User not found"
    });
  }

  users.splice(index, 1);

  res.status(204).send();
});

// SERVER
const PORT = 5000;

app.listen(PORT, () => {
  console.log(`Server running on http://localhost:${PORT}`);
});

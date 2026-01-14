<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8">  
  <title>Focus Planner</title>  
  <meta name="viewport" content="width=device-width, initial-scale=1">  
  <style>  
    body {  
      font-family: Arial, sans-serif;  
      background: #f4f6f8;  
      margin: 0;  
      padding: 20px;  
    }  
    h1 {  
      font-size: 22px;  
    }  
    input, button {  
      width: 100%;  
      padding: 12px;  
      margin-top: 8px;  
      font-size: 16px;  
    }  
    button {  
      background: #3b82f6;  
      color: white;  
      border: none;  
      cursor: pointer;  
    }  
    .task {  
      background: white;  
      padding: 12px;  
      margin-top: 10px;  
      border-radius: 6px;  
      display: flex;  
      justify-content: space-between;  
      align-items: center;  
    }  
    .done {  
      text-decoration: line-through;  
      opacity: 0.5;  
    }  
  </style>  
</head>  
<body>  
  
<h1>Today’s Focus</h1>  
  
<input id="assignment" placeholder="Assignment name">  
<input id="step" placeholder="Small step (10 min)">  
<button onclick="addStep()">Add step</button>  
  
<div id="tasks"></div>  
  
<script>  
  let tasks = JSON.parse(localStorage.getItem("tasks")) || [];  
  
  function addStep() {  
    const text = document.getElementById("step").value;  
    if (!text) return;  
  
    tasks.push({ text, done: false });  
    document.getElementById("step").value = "";  
    save();  
    render();  
  }  
  
  function toggle(index) {  
    tasks[index].done = !tasks[index].done;  
    save();  
    render();  
  }  
  
  function save() {  
    localStorage.setItem("tasks", JSON.stringify(tasks));  
  }  
  
  function render() {  
    const list = document.getElementById("tasks");  
    list.innerHTML = "";  
  
    tasks.slice(0, 5).forEach((task, i) => {  
      const div = document.createElement("div");  
      div.className = "task";  
  
      const span = document.createElement("span");  
      span.textContent = task.text;  
      if (task.done) span.className = "done";  
  
      const btn = document.createElement("button");  
      btn.textContent = "✓";  
      btn.style.width = "50px";  
      btn.onclick = () => toggle(i);  
  
      div.appendChild(span);  
      div.appendChild(btn);  
      list.appendChild(div);  
    });  
  }  
  
  render();  
</script>  
  
</body>  
</html>  

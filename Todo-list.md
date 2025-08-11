<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>To-Do List</title>
    <style>
        body {
            background-color: blue;
        }
        #to {
            margin-top: 200px;
            margin-left: 500px;
            background-color: rgb(43, 226, 98);
            height: 200px;
            width: 500px;
            text-align: center;
        }
        #input1 {
            height: 50px;
            width: 350px;
            font-size: 20px;
            border-radius: 20px;
        }
        #div3 ul {
            position: relative;
            color: white;
            background-color: rgb(111, 0, 255);
            height: 40px;
            width: 70%;
            margin-top: 10px;
            margin-left: 50px;
            font-size: 20px;
            text-align: left;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 10px;
        }
        .delete-btn {
            background-color: transparent;
            color: white;
            border: none;
            cursor: pointer;
            font-size: 20px;
        }
    </style>
</head>
<body>
    <div id="to">
        <h1>TO-DO List</h1>
        <div id="div2">
            <input id="input1" type="text" placeholder="Enter the data">
            <button id="button1" onclick="add()">Add</button>
        </div>
        <div id="div3"></div>
    </div>
    <script>
        let input = document.getElementById("input1");
        let text = document.getElementById("div3");

        window.onload = function() {
            let storedItems = JSON.parse(localStorage.getItem('items')) || [];
            storedItems.forEach(item => {
                createListItem(item);
            });
        };

        function add() {
            if (input.value === "") {
                alert("Please enter text");
            } else {
                let newItem = input.value;
                createListItem(newItem);
                
                let storedItems = JSON.parse(localStorage.getItem('items')) || [];
                storedItems.push(newItem);
                localStorage.setItem('items', JSON.stringify(storedItems));
                
                input.value = "";
            }
        }

        function createListItem(item) {
            let d = document.createElement("ul");
            d.innerHTML = item;
            text.appendChild(d);

            let deleteBtn = document.createElement("button");
            deleteBtn.innerHTML = "&#10006;";
            deleteBtn.classList.add("delete-btn");
            deleteBtn.onclick = function() {
                let storedItems = JSON.parse(localStorage.getItem('items'));
                storedItems = storedItems.filter(i => i !== item);
                localStorage.setItem('items', JSON.stringify(storedItems));
                d.remove();
            };
            d.appendChild(deleteBtn);
        }
    </script>
</body>
</html>

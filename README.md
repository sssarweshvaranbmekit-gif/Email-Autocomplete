 <input type="text" id="email" placeholder="Enter email" onkeyup="suggestEmail()" />
<ul id="suggestions"></ul>

<script>
function suggestEmail() {
    let input = document.getElementById("email").value;
    let suggestions = ["gmail.com", "yahoo.com", "outlook.com"];
    let list = document.getElementById("suggestions");
    list.innerHTML = "";

    if (input.includes("@")) {
        let [name, domain] = input.split("@");
        suggestions.forEach(s => {
            if (s.startsWith(domain)) {
                let li = document.createElement("li");
                li.textContent = name + "@" + s;
                list.appendChild(li);
            }
        });
    }
}
</script>

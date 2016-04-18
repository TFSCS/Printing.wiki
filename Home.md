<html>
    <body>
        Enter the height (inches):
        <input type="text" id="height"><br><br>
        Enter the width (inches):  
        <input type="text" id="width"><br><br>
        <form>
            <input type="radio" name="paper" id="plain" value=".5">Plain Paper<br>
            <input type="radio" name="paper" id="glossy" value="1">Glossy Paper<br>
        </form>
        <button onclick="CostFunction()">Cost of print</button><br><br>
        Cost:
        <p id="FinalCost"></p>
        <script>
            function CostFunction() {
                var height = Number(document.getElementById("height").value);
                var width = Number(document.getElementById("width").value);
                var paper = Number(document.querySelector('input[name = "paper"]:checked').value);
                var cost = height*width/144*paper;
                document.getElementById("FinalCost").innerHTML = cost.toFixed(2) + "$";
            }
        </script>
    </body>
</html>


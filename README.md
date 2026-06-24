# Spiderman-quiz
Spiderman 
function checkAnswer(index){

let buttons = document.querySelectorAll(".option");

if(index === questions[current].c){

buttons[index].style.background = "#16a34a";
buttons[index].style.color = "white";

if(navigator.vibrate){
navigator.vibrate(100);
}

setTimeout(()=>{

score++;
current++;

if(current < questions.length){
showQuestion();
}
else{
finishQuiz();
}

},800);

}
else{

if(navigator.vibrate){
navigator.vibrate([300,150,300]);
}

buttons[index].style.background = "#dc2626";
buttons[index].style.color = "white";

setTimeout(()=>{
buttons[index].style.background = "white";
buttons[index].style.color = "black";
},1000);

let oldText = document.getElementById("question").innerHTML;

document.getElementById("question").innerHTML =
"❌ Wrong Answer! Try Again";

setTimeout(()=>{
document.getElementById("question").innerHTML = oldText;
},1200);

}

}

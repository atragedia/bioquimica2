<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Quiz Bioquímica – Vias Metabólicas</title>
<style>
body {font-family:'Segoe UI',Arial,sans-serif;background:#f6f8fa;color:#222;margin:0;padding:0;}
.container {max-width:820px;margin:auto;background:#fff;box-shadow:0 2px 14px rgba(0,0,0,0.08);border-radius:10px;padding:30px 24px;margin-top:36px;}
h1{text-align:center;color:#117a8b;}
button{background:#117a8b;color:#fff;border:none;padding:12px 24px;border-radius:7px;font-size:1.1rem;margin:16px auto;display:block;cursor:pointer;transition:background 0.2s;}
button:hover{background:#0e606b;}
.question-text{font-size:1.18rem;margin-bottom:18px;color:#1b4f72;}
.options label{display:block;background:#f4f6f9;padding:12px 14px;margin-bottom:10px;border-radius:6px;cursor:pointer;}
.feedback{margin-top:14px;font-weight:bold;border-radius:6px;padding:12px;display:none;}
.correct{background:#e9f7ef;color:#155724;border:1px solid #c3e6cb;}
.incorrect{background:#fdecea;color:#7a1f1f;border:1px solid #f5c6cb;}
.result-list{margin-top:20px;}
.result-item{background:#f9f9f9;padding:10px;border-radius:6px;margin-bottom:10px;}
</style>
</head>
<body>

<div class="container" id="main">
  <h1>Quiz – Bioquímica Metabólica</h1>
  <p style="text-align:center;color:#555;">Glicólise • Glicogênio • Gliconeogênese • Cetogênese • Lipogênese • Lipólise • Ciclo de Krebs • Fosforilação Oxidativa</p>
  <button id="start">Iniciar Avaliação</button>
</div>

<script>
const data = [
{
text:'1. A via glicolítica é uma das principais rotas metabólicas produtoras de energia. Qual das alternativas representa corretamente o saldo final líquido da glicólise aeróbia por molécula de glicose?',
options:[
{text:'2 NADH e 4 ATP',value:'a'},
{text:'2 NADH e 2 ATP',value:'b'},
{text:'4 NADH e 2 ATP',value:'c'},
{text:'2 NADPH e 2 ATP',value:'d'},
{text:'2 FADH2 e 2 ATP',value:'e'}],
correct:'b',
explanation:'A glicólise produz 2 piruvatos, 2 ATP líquidos e 2 NADH.'
},

{
text:'2. Sobre o metabolismo do glicogênio, assinale a alternativa correta.',
options:[
{text:'A glicogênio sintase é ativada pela fosforilação em resposta ao glucagon.',value:'a'},
{text:'O glicogênio hepático é utilizado exclusivamente pelos músculos.',value:'b'},
{text:'A glicogênio fosforilase libera glicose diretamente na forma de glicose-1-fosfato.',value:'c'},
{text:'Os músculos liberam glicose livre para o sangue durante o jejum.',value:'d'},
{text:'A glicogenólise ocorre apenas em situações de hiperglicemia.',value:'e'}],
correct:'c',
explanation:'A glicogênio fosforilase libera glicose-1-fosfato a partir das extremidades do glicogênio.'
},

{
text:'3. A gliconeogênese é uma via essencial durante o jejum prolongado. Qual das enzimas abaixo é exclusiva dessa via e não ocorre na glicólise?',
options:[
{text:'Piruvato desidrogenase',value:'a'},
{text:'Hexoquinase',value:'b'},
{text:'Fosfofrutoquinase-1 (PFK-1)',value:'c'},
{text:'Frutose-1,6-bisfosfatase',value:'d'},
{text:'Aldolase',value:'e'}],
correct:'d',
explanation:'A frutose-1,6-bisfosfatase é essencial para a gliconeogênese e não participa da glicólise.'
},

{
text:'4. A cetogênese ocorre predominantemente no fígado. Qual condição metabólica aumenta significativamente a produção de corpos cetônicos?',
options:[
{text:'Alto consumo de carboidratos',value:'a'},
{text:'Níveis elevados de insulina',value:'b'},
{text:'Jejum prolongado ou diabetes não controlado',value:'c'},
{text:'Inibição da beta-oxidação',value:'d'},
{text:'Superprodução de malonil-CoA',value:'e'}],
correct:'c',
explanation:'O jejum prolongado e o diabetes descontrolado aumentam o acetil-CoA e reduzem oxaloacetato, estimulando a cetogênese.'
},

{
text:'5. A lipogênese (liponeogênese) consiste na síntese de ácidos graxos. O precursor imediato para a síntese de malonil-CoA é:',
options:[
{text:'Acetil-CoA',value:'a'},
{text:'Oxaloacetato',value:'b'},
{text:'Propionil-CoA',value:'c'},
{text:'Piruvato',value:'d'},
{text:'Glicerol-3-fosfato',value:'e'}],
correct:'a',
explanation:'A acetil-CoA carboxilase transforma acetil-CoA em malonil-CoA.'
},

{
text:'6. Em relação à lipólise, assinale a alternativa correta.',
options:[
{text:'É estimulada pela insulina.',value:'a'},
{text:'Depende da ação da lipase hormônio sensível.',value:'b'},
{text:'Ocorre apenas no fígado.',value:'c'},
{text:'Inibe a beta-oxidação.',value:'d'},
{text:'Aumenta quando há abundância de glicose.',value:'e'}],
correct:'b',
explanation:'A lipase hormônio-sensível é ativada por adrenalina e glucagon, liberando ácidos graxos.'
},

{
text:'7. No ciclo de Krebs, o primeiro passo consiste na formação de citrato. Essa etapa envolve a condensação entre:',
options:[
{text:'Acetil-CoA e piruvato',value:'a'},
{text:'Oxaloacetato e acetil-CoA',value:'b'},
{text:'Fumarato e succinato',value:'c'},
{text:'Malato e NAD+',value:'d'},
{text:'Citrato e ATP',value:'e'}],
correct:'b',
explanation:'O ciclo inicia com oxaloacetato + acetil-CoA → citrato.'
},

{
text:'8. Na fosforilação oxidativa, o oxigênio molecular atua como:',
options:[
{text:'Primeiro a receber elétrons da cadeia respiratória',value:'a'},
{text:'Carreador intermediário entre NADH e FADH2',value:'b'},
{text:'Aceptor final de elétrons, formando água',value:'c'},
{text:'Fonte de prótons para o gradiente eletroquímico',value:'d'},
{text:'Substrato da ATP sintase',value:'e'}],
correct:'c',
explanation:'O O2 é o aceptor final de elétrons e forma água ao final da cadeia.'
},

{
text:'9. A via glicolítica possui duas fases principais: preparatória e de geração de energia. Qual das alternativas representa corretamente uma reação da fase preparatória?',
options:[
{text:'Conversão de gliceraldeído-3-fosfato em 1,3-bisfosfoglicerato',value:'a'},
{text:'Formação de piruvato',value:'b'},
{text:'Fosforilação da glicose pela hexoquinase',value:'c'},
{text:'Formação de ATP pela piruvato quinase',value:'d'},
{text:'Redução de NAD+ em NADH',value:'e'}],
correct:'c',
explanation:'A fase preparatória envolve consumo de ATP, incluindo a fosforilação da glicose.'
},

{
text:'10. Durante exercício intenso, o músculo esquelético converte piruvato em lactato. Essa reação tem como principal função:',
options:[
{text:'Produzir acetil-CoA rapidamente',value:'a'},
{text:'Regenerar NAD+ para manter a glicólise funcionando',value:'b'},
{text:'Realizar fosforilação oxidativa',value:'c'},
{text:'Aumentar o pH intracelular',value:'d'},
{text:'Aumentar a síntese de glicogênio',value:'e'}],
correct:'b',
explanation:'A regeneração de NAD+ permite que a glicólise continue produzindo ATP em anaerobiose.'
}
];

const pointsPerQuestion = 3;
let current = 0, score = 0, userAnswers = [];
const main = document.getElementById('main');
const start = document.getElementById('start');

start.onclick = () => showQuestion();

function showQuestion() {
  const q = data[current];
  main.innerHTML = `
    <div class='question-text'><b>QUESTÃO ${current + 1} (${pointsPerQuestion} pts):</b><br>${q.text}</div>
    <div class='options'>
      ${q.options.map(o => `<label><input type='radio' name='opt' value='${o.value}'> ${o.text}</label>`).join('')}
    </div>
    <button id='check'>Verificar</button>
    <div class='feedback' id='fb'></div>
  `;
  document.getElementById('check').onclick = () => check(q);
}

function check(q) {
  const selected = document.querySelector("input[name=opt]:checked");
  const fb = document.getElementById("fb");

  if (!selected) {
    fb.textContent = "Selecione uma opção!";
    fb.className = "feedback incorrect";
    fb.style.display = "block";
    return;
  }

  const chosen = selected.value;

  userAnswers.push({question: q.text, chosen, correct: q.correct, explanation: q.explanation});

  if (chosen === q.correct) {
    score += pointsPerQuestion;
    fb.className = "feedback correct";
    fb.innerHTML = "✅ Correto! " + q.explanation;
  } else {
    fb.className = "feedback incorrect";
    fb.innerHTML = "❌ Incorreto. " + q.explanation;
  }

  fb.style.display = "block";

  setTimeout(() => {
    current++;
    current < data.length ? showQuestion() : result();
  }, 1200);
}

function result() {
  let html = `
    <h2 style='text-align:center;color:#117a8b;'>Resultado Final</h2>
    <p style='text-align:center;font-size:1.1rem;'>Sua nota: <b>${score} / ${data.length * pointsPerQuestion}</b></p>
    <div class='result-list'>
  `;

  userAnswers.forEach((a, i) => {
    html += `
      <div class='result-item'>
        <b>${i + 1}. ${a.question}</b><br>
        ${a.chosen === a.correct 
          ? "<span style='color:green;'>Você acertou.</span>"
          : `<span style='color:red;'>Você marcou ${a.chosen.toUpperCase()}, o correto era ${a.correct.toUpperCase()}.</span>`}
        <br><em>Explicação:</em> ${a.explanation}
      </div>
    `;
  });

  html += `
    </div>
    <button onclick='location.reload()'>Refazer Avaliação</button>
  `;

  main.innerHTML = html;
}
</script>

</body>
</html>

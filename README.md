<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AGER - eSocial SST</title>
<style>
*{box-sizing:border-box;font-family:Arial,sans-serif}
body{margin:0;background:#f0f4f0;color:#222}
header{background:#0a5c36;color:#fff;padding:16px;text-align:center;position:relative}
header b{font-size:22px;letter-spacing:1px}
.logout{position:absolute;right:12px;top:12px;background:#fff;color:#0a5c36;border:0;padding:7px 12px;border-radius:20px;font-weight:bold;cursor:pointer}
nav{display:flex;background:#fff;position:sticky;top:0;box-shadow:0 2px 5px #0001;flex-wrap:wrap}
nav button{flex:1;padding:13px;border:0;background:#fff;cursor:pointer;font-weight:bold;color:#0a5c36;min-width:90px}
nav button.active{background:#0a5c36;color:#fff}
main{padding:14px;max-width:900px;margin:auto}
.card{background:#fff;border-radius:12px;padding:16px;margin-bottom:14px;box-shadow:0 2px 8px #0001}
h3{margin:0 0 12px;color:#0a5c36}
label{display:block;font-size:13px;margin:10px 0 4px;font-weight:bold}
input,select,textarea{width:100%;padding:11px;border:1px solid #ccc;border-radius:8px;font-size:15px}
.row{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.btn{background:#0a5c36;color:#fff;border:0;padding:13px;border-radius:9px;width:100%;font-size:16px;font-weight:bold;margin-top:14px;cursor:pointer}
.btn2{background:#e8f5ee;color:#0a5c36;border:1px solid #0a5c36}
.btnSmall{width:auto;padding:8px 12px;font-size:13px;margin-top:0}
table{width:100%;border-collapse:collapse;font-size:13px}
td,th{border-bottom:1px solid #eee;padding:8px;text-align:left;vertical-align:top}
.badge{padding:4px 8px;border-radius:20px;font-size:11px;font-weight:bold;white-space:nowrap}
.ok{background:#d4edda;color:#155724}.pend{background:#fff3cd;color:#856404}
.hidden{display:none}
pre{background:#111;color:#7CFC9A;padding:12px;border-radius:8px;overflow:auto;font-size:12px;white-space:pre-wrap}
small.mut{color:#666}
.check{display:flex;gap:8px;align-items:center;margin:6px 0;font-size:14px}
.check input{width:auto}
/* LOGIN */
#loginPage{min-height:100vh;display:flex;align-items:center;justify-content:center;padding:20px;background:#0a5c36}
.loginBox{background:#fff;width:100%;max-width:380px;border-radius:16px;padding:24px;text-align:center;box-shadow:0 10px 30px #0003}
.loginBox h1{color:#0a5c36;margin:0;font-size:28px;letter-spacing:2px}
.loginBox p{color:#666;font-size:13px}
.loginBox input{text-align:left}
.loginBox .btn{margin-top:16px}
@media print{ nav,header button,.noPrint{display:none!important} body{background:#fff} .card{box-shadow:none;border:1px solid #ddd} }
</style>
</head>
<body>

<!-- TELA LOGIN -->
<div id="loginPage">
<div class="loginBox">
<h1>AGER</h1>
<p>Medicina e Segurança do Trabalho<br><b>Plataforma eSocial SST</b></p>
<label style="text-align:left">Usuário</label>
<input id="loginUser" placeholder="ager" value="ager">
<label style="text-align:left">Senha</label>
<input id="loginPass" type="password" placeholder="ager123" value="ager123">
<button class="btn" onclick="fazerLogin()">Entrar</button>
<p id="loginErro" style="color:red"></p>
<p><small>Usuário teste: <b>ager</b> / Senha: <b>ager123</b><br>Depois você me fala quais usuários reais quer criar.</small></p>
</div>
</div>

<!-- APP -->
<div id="app" class="hidden">
<header><b>AGER</b><small>Medicina e Segurança do Trabalho • eSocial SST</small>
<button class="logout" onclick="sair()">Sair ⏻</button></header>
<nav>
<button onclick="show('dash')" id="b-dash" class="active">Dashboard</button>
<button onclick="show('emp')" id="b-emp">Empresas</button>
<button onclick="show('func')" id="b-func">Funcionários</button>
<button onclick="show('evento')" id="b-evento">Novo Evento</button>
<button onclick="show('relatorio')" id="b-relatorio">Relatório</button>
</nav>
<main>
<div id="dash">
<div class="card"><h3>📊 Resumo</h3><div id="resumo"></div>
<div style="margin-top:10px;display:flex;gap:8px;flex-wrap:wrap" class="noPrint">
<button class="btn btn2 btnSmall" onclick="filtrar('Todos')">Todos</button>
<button class="btn btn2 btnSmall" onclick="filtrar('S-2220')">S-2220</button>
<button class="btn btn2 btnSmall" onclick="filtrar('S-2210')">S-2210</button>
<button class="btn btn2 btnSmall" onclick="filtrar('S-2240')">S-2240</button>
<button class="btn btn2 btnSmall" onclick="filtrar('S-2230')">S-2230</button>
</div></div>
<div class="card"><h3>📋 Eventos</h3><div id="listaEventos"></div></div>
<div class="card"><h3>🧾 XML Gerado</h3><pre id="xmlOut">Nenhum evento gerado ainda.</pre><small class="mut">Protótipo: validação + XML local. Envio oficial exige certificado digital e-CNPJ.</small></div>
</div>

<div id="emp" class="hidden">
<div class="card"><h3>🏢 Cadastrar Empresa</h3>
<label>Razão Social</label><input id="e_nome" placeholder="Ex: Prefeitura Municipal de Torixoréu">
<div class="row"><div><label>CNPJ</label><input id="e_cnpj"></div><div><label>CNAE</label><input id="e_cnae"></div></div>
<label>Responsável</label><input id="e_resp">
<button class="btn" onclick="addEmpresa()">Salvar Empresa</button></div>
<div class="card"><h3>Empresas</h3><div id="listaEmp"></div></div>
</div>

<div id="func" class="hidden">
<div class="card"><h3>👷 Cadastrar Funcionário</h3>
<label>Empresa</label><select id="f_emp"></select>
<label>Nome Completo</label><input id="f_nome">
<div class="row"><div><label>CPF</label><input id="f_cpf"></div><div><label>Data Admissão</label><input type="date" id="f_adm"></div></div>
<div class="row"><div><label>Cargo</label><input id="f_cargo"></div><div><label>Setor</label><input id="f_setor"></div></div>
<button class="btn" onclick="addFunc()">Salvar Funcionário</button></div>
<div class="card"><h3>Funcionários</h3><div id="listaFunc"></div></div>
</div>

<div id="evento" class="hidden">
<div class="card"><h3>📤 Novo Evento eSocial</h3>
<label>Tipo de Evento</label>
<select id="ev_tipo" onchange="trocaTipo()">
<option value="S-2220">S-2220 - ASO</option>
<option value="S-2210">S-2210 - CAT</option>
<option value="S-2240">S-2240 - Riscos</option>
<option value="S-2230">S-2230 - Afastamento</option>
</select>
<label>Funcionário</label><select id="ev_func"></select>
<label>Empresa</label><select id="ev_emp"></select>
<div id="form2220">
<div class="row"><div><label>Tipo de ASO</label><select id="aso_tipo"><option>Admissional</option><option>Periódico</option><option>Demissional</option><option>Retorno ao Trabalho</option><option>Mudança de Função</option></select></div><div><label>Data do Exame</label><input type="date" id="aso_data"></div></div>
<label>Resultado</label><select id="aso_res"><option>Apto</option><option>Inapto</option><option>Apto com Restrição</option></select>
<label>Médico / CRM</label><input id="aso_med">
</div>
<div id="form2210" class="hidden">
<div class="row"><div><label>Data do Acidente</label><input type="date" id="cat_data"></div><div><label>Hora</label><input type="time" id="cat_hora"></div></div>
<label>Tipo</label><select id="cat_tipo"><option>Típico</option><option>Trajeto</option><option>Doença Ocupacional</option></select>
<label>Descrição</label><textarea id="cat_desc" rows="3"></textarea>
<label>CID</label><input id="cat_cid">
</div>
<div id="form2240" class="hidden">
<div class="row"><div><label>Data Início</label><input type="date" id="r2240_data"></div><div><label>Setor / Local</label><input id="r2240_local"></div></div>
<label>Riscos</label>
<div class="check"><input type="checkbox" value="Ruído" class="risco"> Ruído</div>
<div class="check"><input type="checkbox" value="Poeira / Sílica" class="risco"> Poeira / Sílica</div>
<div class="check"><input type="checkbox" value="Químico" class="risco"> Químico</div>
<div class="check"><input type="checkbox" value="Calor" class="risco"> Calor</div>
<div class="check"><input type="checkbox" value="Biológico" class="risco"> Biológico</div>
<div class="check"><input type="checkbox" value="Ergonômico" class="risco"> Ergonômico</div>
<label>Usa EPI?</label><select id="r2240_epi"><option>Sim - Eficaz</option><option>Sim - Não eficaz</option><option>Não utiliza</option></select>
<label>Observações</label><textarea id="r2240_obs" rows="2"></textarea>
</div>
<div id="form2230" class="hidden">
<div class="row"><div><label>Início Afastamento</label><input type="date" id="af_inicio"></div><div><label>Fim Previsto</label><input type="date" id="af_fim"></div></div>
<label>Motivo</label><select id="af_motivo"><option>Acidente de Trabalho</option><option>Doença Ocupacional</option><option>Doença Comum</option><option>Licença Maternidade</option><option>Outros</option></select>
<label>CID</label><input id="af_cid"><label>Observações</label><textarea id="af_obs" rows="2"></textarea>
</div>
<button class="btn" onclick="enviarEvento()">Validar e Gerar XML</button>
<button class="btn btn2" onclick="simularEnvio()">Simular Envio para eSocial</button>
<p id="msgEvento"></p>
</div>
</div>

<!-- RELATÓRIO -->
<div id="relatorio" class="hidden">
<div class="card"><h3>📄 Relatório - AGER eSocial</h3>
<label>Filtrar por Empresa</label><select id="rel_emp" onchange="renderRel()"><option value="">Todas as empresas</option></select>
<label>Filtrar por Tipo</label><select id="rel_tipo" onchange="renderRel()"><option value="">Todos os tipos</option><option>S-2220</option><option>S-2210</option><option>S-2240</option><option>S-2230</option></select>
<div id="relConteudo" style="margin-top:14px"></div>
<div class="noPrint" style="display:flex;gap:10px;flex-wrap:wrap">
<button class="btn" style="flex:1" onclick="window.print()">🖨️ Imprimir / Salvar em PDF</button>
<button class="btn btn2" style="flex:1" onclick="exportarCSV()">📥 Exportar Excel (CSV)</button>
</div>
<p class="noPrint"><small class="mut">Dica: em Imprimir, escolha "Salvar como PDF" no destino.</small></p>
</div>
</div>
</main>
</div>

<script>
let empresas = JSON.parse(localStorage.getItem('ager_emp')||'[]');
let funcs = JSON.parse(localStorage.getItem('ager_func')||'[]');
let eventos = JSON.parse(localStorage.getItem('ager_ev')||'[]');
let filtroAtual='Todos';
const USUARIOS={ager:'ager123',admin:'admin123'};
function fazerLogin(){let u=document.getElementById('loginUser').value.trim().toLowerCase(),p=document.getElementById('loginPass').value;if(USUARIOS[u]&&USUARIOS[u]===p){localStorage.setItem('ager_logado',u);document.getElementById('loginPage').style.display='none';document.getElementById('app').classList.remove('hidden');render();}else{document.getElementById('loginErro').textContent='Usuário ou senha incorretos.';}}
function sair(){localStorage.removeItem('ager_logado');location.reload();}
if(localStorage.getItem('ager_logado')){document.getElementById('loginPage').style.display='none';document.getElementById('app').classList.remove('hidden');}
function show(id){['dash','emp','func','evento','relatorio'].forEach(x=>{document.getElementById(x).classList.toggle('hidden',x!==id);document.getElementById('b-'+x).classList.toggle('active',x===id);});if(id==='relatorio')renderRel();}
function filtrar(f){filtroAtual=f;render();}
function trocaTipo(){let t=document.getElementById('ev_tipo').value;['2220','2210','2240','2230'].forEach(c=>document.getElementById('form'+c).classList.toggle('hidden','S-'+c!==t));}
function save(){localStorage.setItem('ager_emp',JSON.stringify(empresas));localStorage.setItem('ager_func',JSON.stringify(funcs));localStorage.setItem('ager_ev',JSON.stringify(eventos));render();}
function addEmpresa(){let n=document.getElementById('e_nome').value.trim(),c=document.getElementById('e_cnpj').value.trim();if(!n||!c)return alert('Preencha nome e CNPJ');empresas.push({nome:n,cnpj:c,cnae:document.getElementById('e_cnae').value,resp:document.getElementById('e_resp').value});save();alert('Empresa salva!');}
function addFunc(){let e=document.getElementById('f_emp').value;if(e==='')return alert('Cadastre uma empresa primeiro');let n=document.getElementById('f_nome').value.trim(),cpf=document.getElementById('f_cpf').value.trim();if(!n||cpf.length<11)return alert('Preencha nome e CPF válido');funcs.push({emp:e,nome:n,cpf:cpf,adm:document.getElementById('f_adm').value,cargo:document.getElementById('f_cargo').value,setor:document.getElementById('f_setor').value});save();alert('Funcionário salvo!');}
function enviarEvento(){
let tipo=document.getElementById('ev_tipo').value, fi=document.getElementById('ev_func').value, ei=document.getElementById('ev_emp').value;
if(fi===''||ei==='')return alert('Selecione funcionário e empresa');
let f=funcs[fi], e=empresas[ei], detalhe='', erro='';
if(tipo==='S-2220'){let d=document.getElementById('aso_data').value;if(!d)erro='Data do exame é obrigatória';detalhe=`ASO ${document.getElementById('aso_tipo').value} - ${document.getElementById('aso_res').value} - ${d} - ${document.getElementById('aso_med').value}`;}
if(tipo==='S-2210'){let d=document.getElementById('cat_data').value, cid=document.getElementById('cat_cid').value;if(!d)erro='Data do acidente é obrigatória';if(!cid)erro+=' CID é obrigatório';detalhe=`CAT ${document.getElementById('cat_tipo').value} - ${d} ${document.getElementById('cat_hora').value} - CID ${cid} - ${document.getElementById('cat_desc').value}`;}
if(tipo==='S-2240'){let d=document.getElementById('r2240_data').value;let riscos=[...document.querySelectorAll('.risco:checked')].map(x=>x.value).join(', ');if(!d)erro='Data de início é obrigatória';if(!riscos)erro+=' Selecione ao menos 1 risco';detalhe=`RISCOS: ${riscos} - Início ${d} - Local ${document.getElementById('r2240_local').value} - EPI: ${document.getElementById('r2240_epi').value} - ${document.getElementById('r2240_obs').value}`;}
if(tipo==='S-2230'){let ini=document.getElementById('af_inicio').value, fim=document.getElementById('af_fim').value, cid=document.getElementById('af_cid').value;if(!ini)erro='Data de início é obrigatória';if(!fim)erro+=' Data fim é obrigatória';if(!cid)erro+=' CID é obrigatório';if(ini&&fim&&fim<ini)erro+=' Fim não pode ser antes do início';detalhe=`AFASTAMENTO ${document.getElementById('af_motivo').value} - ${ini} até ${fim} - CID ${cid} - ${document.getElementById('af_obs').value}`;}
if(erro){document.getElementById('msgEvento').innerHTML='<b style="color:red">❌ '+erro+'</b>';return;}
let ev={tipo,func:f.nome,cpf:f.cpf,emp:e.nome,data:new Date().toLocaleString('pt-BR'),detalhe,status:'Pendente'};
eventos.unshift(ev);save();
document.getElementById('xmlOut').textContent=`<eSocial><evt>${tipo}</evt><empregador><cnpj>${e.cnpj}</cnpj></empregador><trabalhador><cpf>${f.cpf}</cpf><nome>${f.nome}</nome></trabalhador><detalhes>${detalhe}</detalhes></eSocial>`;
document.getElementById('msgEvento').innerHTML='<b style="color:green">✅ Validado! XML gerado.</b>';show('dash');
}
function simularEnvio(){let p=eventos.find(e=>e.status==='Pendente');if(!p)return alert('Nenhum evento pendente');p.status='Enviado';p.protocolo=Math.random().toString(36).slice(2,10).toUpperCase();save();alert('✅ Enviado! Protocolo: '+p.protocolo);}
function getRelFiltrado(){let fe=document.getElementById('rel_emp').value, ft=document.getElementById('rel_tipo').value;return eventos.filter(ev=>(!fe||ev.emp===fe)&&(!ft||ev.tipo===ft));}
function renderRel(){
let lista=getRelFiltrado();
document.getElementById('relConteudo').innerHTML=`<p><b>AGER Medicina e Segurança do Trabalho</b><br>Relatório eSocial - Gerado em ${new Date().toLocaleString('pt-BR')}<br>Total: <b>${lista.length}</b> eventos | Enviados: <b>${lista.filter(e=>e.status==='Enviado').length}</b> | Pendentes: <b>${lista.filter(e=>e.status==='Pendente').length}</b></p>`+(lista.length?`<table><tr><th>Tipo</th><th>Funcionário</th><th>Empresa</th><th>Detalhes</th><th>Status</th></tr>${lista.map(ev=>`<tr><td>${ev.tipo}</td><td>${ev.func}<br><small>${ev.cpf}</small></td><td>${ev.emp}</td><td><small>${ev.detalhe}<br>${ev.data} ${ev.protocolo?'| Prot: '+ev.protocolo:''}</small></td><td>${ev.status}</td></tr>`).join('')}</table>`:'<p>Nenhum evento neste filtro.</p>');
}
function exportarCSV(){let lista=getRelFiltrado();if(!lista.length)return alert('Nenhum evento para exportar');let csv='Tipo;Funcionario;CPF;Empresa;Detalhes;Data;Status;Protocolo\n'+lista.map(ev=>`"${ev.tipo}";"${ev.func}";"${ev.cpf}";"${ev.emp}";"${ev.detalhe.replace(/"/g,"'")}";"${ev.data}";"${ev.status}";"${ev.protocolo||''}"`).join('\n');let blob=new Blob(['\ufeff'+csv],{type:'text/csv'});let a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download='relatorio-ager-esocial.csv';a.click();}
function render(){
document.getElementById('f_emp').innerHTML=empresas.map((e,i)=>`<option value="${i}">${e.nome}</option>`).join('')||'<option value="">Sem empresa</option>';
document.getElementById('ev_emp').innerHTML=document.getElementById('f_emp').innerHTML;
document.getElementById('ev_func').innerHTML=funcs.map((f,i)=>`<option value="${i}">${f.nome} - ${f.cpf}</option>`).join('')||'<option value="">Sem funcionário</option>';
document.getElementById('rel_emp').innerHTML='<option value="">Todas as empresas</option>'+empresas.map(e=>`<option value="${e.nome}">${e.nome}</option>`).join('');
document.getElementById('listaEmp').innerHTML=empresas.length?`<table>${empresas.map(e=>`<tr><td><b>${e.nome}</b><br><small>${e.cnpj} - ${e.cnae||''}</small></td></tr>`).join('')}</table>`:'Nenhuma empresa ainda.';
document.getElementById('listaFunc').innerHTML=funcs.length?`<table>${funcs.map(f=>`<tr><td><b>${f.nome}</b><br><small>${f.cpf} - ${f.cargo} / ${f.setor}</small></td></tr>`).join('')}</table>`:'Nenhum funcionário ainda.';
let lista = filtroAtual==='Todos'?eventos:eventos.filter(e=>e.tipo===filtroAtual);
document.getElementById('listaEventos').innerHTML=lista.length?`<table>${lista.slice(0,20).map(ev=>`<tr><td><b>${ev.tipo}</b> - ${ev.func}<br><small>${ev.emp} - ${ev.detalhe}<br>${ev.data} ${ev.protocolo?'| Prot: '+ev.protocolo:''}</small></td><td><span class="badge ${ev.status==='Enviado'?'ok':'pend'}">${ev.status}</span></td></tr>`).join('')}</table>`:'Nenhum evento ainda.';
document.getElementById('resumo').innerHTML=`🏢 Empresas: <b>${empresas.length}</b> | 👷 Funcionários: <b>${funcs.length}</b> | 📤 Eventos: <b>${eventos.length}</b> | ✅ Enviados: <b>${eventos.filter(e=>e.status==='Enviado').length}</b> | ⏳ Pendentes: <b>${eventos.filter(e=>e.status==='Pendente').length}</b>`;
}
render();
</script>
</body>
</html>

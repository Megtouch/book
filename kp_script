(function(){
  /* Источники данных: пробуются по очереди. Первый — эндпоинт твоего бота
     (впиши URL, когда поднимешь; обязательно HTTPS и заголовок Access-Control-Allow-Origin).
     Второй — резерв: опубликованный лист Google. */
  var SOURCES=[
    'https://script.google.com/macros/s/AKfycbxNWRJD5pIxQ-JaQdrm7brnNDXH3onqG3yaUV8qmshhbrDVjM7nbU0wgQrmZQ987rY/exec',  // Apps Script (основной)
    'https://docs.google.com/spreadsheets/d/e/2PACX-1vSpLoSB1SmJmMa0OoHEH6tjc3tTcO2ZL5Ced4mvYbi1bSomJgl3JfHKqF9LyqxQE03PVd_ISYPWU6-X/pub?gid=1703056962&single=true&output=csv'
  ];
  var BK_MIN=1200;      // минимум показа спиннера
  var BK_TIMEOUT=15000; // максимум ожидания таблицы

  var book=document.querySelector('.army-book');
  if(!book)return;
  var body=book.querySelector('.army-body');
  book.className+=' js-anim bk-loading';

  /* ── лоадер под шапкой ── */
  var ldr=document.createElement('div');
  ldr.className='bk-loader';
  ldr.innerHTML='<div class="bk-ring"></div><div class="bk-ltext">Загрузка Книги Почёта…</div><div class="bk-lsub">Загрузка может занимать до 30 секунд</div>';
  var hero=book.querySelector('.army-hero');
  if(hero&&hero.nextSibling)book.insertBefore(ldr,hero.nextSibling);
  else book.insertBefore(ldr,book.firstChild);
  var bkStart=+new Date();
  function hideLoader(cb){
    var left=BK_MIN-((+new Date())-bkStart);
    setTimeout(function(){
      ldr.className+=' hide';
      setTimeout(function(){
        if(ldr.parentNode)ldr.parentNode.removeChild(ldr);
        if(cb)cb();
      },450);
    },left>0?left:0);
  }
  function showError(msg){
    hideLoader(function(){
      body.innerHTML='<div class="bk-error">'+msg+'</div>';
      book.className=book.className.replace(' bk-loading','')+' bk-loaded';
    });
  }

  /* ── CSV-парсер ── */
  function parseCSV(t){
    var rows=[],row=[],cell='',q=false,i,c;
    for(i=0;i<t.length;i++){
      c=t[i];
      if(q){
        if(c==='"'){if(t[i+1]==='"'){cell+='"';i++;}else q=false;}
        else cell+=c;
      }else{
        if(c==='"')q=true;
        else if(c===','){row.push(cell);cell='';}
        else if(c==='\n'||c==='\r'){
          if(c==='\r'&&t[i+1]==='\n')i++;
          row.push(cell);cell='';rows.push(row);row=[];
        }else cell+=c;
      }
    }
    if(cell.length||row.length){row.push(cell);rows.push(row);}
    return rows;
  }

  var esc=function(s){return String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;');};

  /* ── цвет по разделу (для 9 мая и неизвестных — по должности) ── */
  function branchClass(sec,title){
    if(/Герои/i.test(sec))return 'b-hero';
    if(sec.indexOf('9 мая')>-1||sec.indexOf('9мая')>-1)return 'b-may';
    if(/Ш\s*ПВО/i.test(sec))return 'b-staff';
    if(/УВП/i.test(sec))return 'b-vp';
    if(/ГУК/i.test(sec))return 'b-guk';
    if(/ВВС/i.test(sec))return 'b-vvs';
    if(/ВА/i.test(sec))return 'b-va';
    if(/СВ/i.test(sec))return 'b-sv';
    if(/ВМУ/i.test(sec))return 'b-med';
    var t=(title||'').toLowerCase();
    if(/медицин/.test(t))return 'b-med';
    if(/полици|комендант/.test(t))return 'b-vp';
    if(/кадров|кадры/.test(t))return 'b-guk';
    if(/сухопутн|мотострелк|стрелок/.test(t))return 'b-sv';
    if(/авиацион|воздушн|пилот|лётчик|летчик/.test(t))return 'b-vvs';
    if(/академ|курсант/.test(t)||/ ва /.test(' '+t+' '))return 'b-va';
    return 'b-staff';
  }

  /* ── названия наград: колонка 1 — звание, остальное — медали ── */
  function awardText(header,isFirst){
    var name=header.replace(/^\s*"|"\s*$/g,'').trim();
    var m=name.match(/^"(.*)"(.*)$/);
    if(m)name=m[1]+m[2];
    if(isFirst)return 'Звание "'+name+'"';
    if(/степени|"/.test(header)){
      var mm=header.match(/^\s*"(.+?)"(.*)$/);
      if(mm)return 'Медаль "'+mm[1]+'"'+mm[2].replace(/"$/,'');
    }
    return 'Медаль "'+name+'"';
  }

  /* ── структура секций ── */
  var STRIP='https://i.imgur.com/tyNr6TU.png'; // полоска СЕРВЕР #1 — МО
  var LAYOUT=[
    {title:'Герои Республики Провинция',keys:['Герои Провинции']},
    {title:'Руководящий состав',subs:[
      ['РС - Ш ПВО','Штаб Провинциального военного округа','https://i.imgur.com/AyulgR6.png'],
      ['РС - УВП','Боевая часть — Управление военной полиции','https://i.imgur.com/MZ8G321.png'],
      ['РС - СВ','Боевая часть — Сухопутные войска','https://i.imgur.com/IBqNlQ8.png'],
      ['РС - ВВС','Боевая часть — Военно-воздушные силы','https://i.imgur.com/vIQbIjI.png'],
      ['РС - ВА','Учебная часть — Военная академия','https://i.imgur.com/1XCdF3G.png'],
      ['РС - ГУК','Кадровая часть — Главное управление кадров','https://i.imgur.com/uM9wlyK.png']]},
    {title:'Младший состав',subs:[
      ['МС - СВ','Боевая часть — Сухопутные войска','https://i.imgur.com/IBqNlQ8.png'],
      ['МС - ВВС','Боевая часть — Военно-воздушные силы','https://i.imgur.com/vIQbIjI.png'],
      ['МС - ВА','Учебная часть — Военная академия','https://i.imgur.com/1XCdF3G.png'],
      ['МС - ГУК','Кадровая часть — Главное управление кадров','https://i.imgur.com/uM9wlyK.png']]},
    {title:'Военно-медицинское управление',keys:['ВМУ']},
    {title:'Участники выставки 9 мая',keys:['9 мая']}
  ];

  function cardHTML(p){
    var b=branchClass(p.section,p.title);
    var h='';
    if(p.photo)h+='<p class="bk-photo"><img src="'+esc(p.photo)+'" alt="плашка" loading="lazy" /></p>\n';
    h+='<div class="ipsSpoiler '+b+'" data-ipsspoiler="">'+
       '<div class="ipsSpoiler_header"><span>Спойлер</span></div>'+
       '<div class="ipsSpoiler_contents">'+
       '<p class="medal-block">'+
       '<span class="entry-title"><strong><span class="m-arrow">►</span><span style="color:#fff1e3;"><span style="font-size:16px;">'+esc(p.title)+'</span></span></strong></span>';
    for(var i=0;i<p.awards.length;i++){
      h+='<span class="medal-line"><span class="m-dot"></span><span style="color:#fff1e3;"><span style="font-size:16px;">'+esc(p.awards[i])+(i<p.awards.length-1?';':'.')+'</span></span></span>';
    }
    h+='</p></div></div>\n';
    return h;
  }

  function render(rows){
    var headers=rows[1];
    var people=[];
    for(var i=2;i<rows.length;i++){
      var r=rows[i];
      if(!r[0]||!r[0].trim())continue;
      var awards=[];
      for(var c=3;c<headers.length;c++){
        if(String(r[c]).trim().toUpperCase()==='TRUE')awards.push(awardText(headers[c],c===3));
      }
      people.push({
        title:r[0].replace(/^\s*►\s*/,'').trim(),
        section:(r[1]||'').trim(),
        photo:(r[2]||'').trim(),
        awards:awards
      });
    }
    if(!people.length)throw new Error('empty');

    /* группировка */
    var bySec={};
    people.forEach(function(p){(bySec[p.section]=bySec[p.section]||[]).push(p);});
    var used={};
    var SEP='<p class="bk-sep"><img src="'+STRIP+'" alt="" loading="lazy" /></p>\n';
    var html='';
    LAYOUT.forEach(function(sec){
      var inner='',count=0;
      if(sec.keys){
        sec.keys.forEach(function(k){
          var cards=(bySec[k]||[]).map(function(p){count++;return cardHTML(p);});
          inner+=cards.join(SEP);
          used[k]=1;
        });
      }else{
        sec.subs.forEach(function(s){
          var arr=bySec[s[0]]||[];used[s[0]]=1;
          if(!arr.length)return;
          if(s[2])inner+='<p class="bk-emblem"><img src="'+s[2]+'" alt="" loading="lazy" /></p>\n';
          inner+='<p class="bk-subtitle">'+esc(s[1])+'</p>\n';
          inner+='<div class="ipsSpoiler '+branchClass(s[0],'')+'" data-ipsspoiler="">'+
                 '<div class="ipsSpoiler_header"><span>Спойлер</span></div>'+
                 '<div class="ipsSpoiler_contents">'+
                 arr.map(function(p){count++;return cardHTML(p);}).join(SEP)+
                 '</div></div>\n';
        });
      }
      if(!count)return;
      html+='<p class="bk-strip"><img src="'+STRIP+'" alt="" /></p>\n'+
            '<p class="bk-sectitle">'+esc(sec.title)+'</p>\n'+
            '<div class="ipsSpoiler" data-ipsspoiler=""><div class="ipsSpoiler_header"><span>Спойлер</span></div><div class="ipsSpoiler_contents">'+inner+'</div></div>\n';
    });
    /* неизвестные разделы из таблицы — в конец */
    Object.keys(bySec).forEach(function(k){
      if(used[k])return;
      var inner=bySec[k].map(function(p){return cardHTML(p);}).join(SEP);
      html+='<p class="bk-strip"><img src="'+STRIP+'" alt="" /></p>\n'+
            '<p class="bk-sectitle">'+esc(k)+'</p>\n'+
            '<div class="ipsSpoiler" data-ipsspoiler=""><div class="ipsSpoiler_header"><span>Спойлер</span></div><div class="ipsSpoiler_contents">'+inner+'</div></div>\n';
    });
    body.innerHTML=html;
    return people.length;
  }

  /* ── спойлеры: плавное раскрытие ── */
  function initSpoilers(){
    var sps=book.querySelectorAll('.ipsSpoiler');
    for(var i=0;i<sps.length;i++)(function(sp){
      var c=null,hd=null,ch=sp.children,j;
      for(j=0;j<ch.length;j++){
        if((' '+ch[j].className+' ').indexOf(' ipsSpoiler_header ')>-1)hd=ch[j];
        if((' '+ch[j].className+' ').indexOf(' ipsSpoiler_contents ')>-1)c=ch[j];
      }
      if(!c||!hd)return;
      var inner=document.createElement('div');
      inner.className='sp-inner';
      while(c.firstChild)inner.appendChild(c.firstChild);
      c.appendChild(inner);
      var lbl=hd.querySelector('span');
      function setLbl(){if(lbl)lbl.textContent=(sp.className.indexOf('open')>-1)?'Свернуть':'Развернуть';}
      function toggle(){
        if(sp.className.indexOf(' open')>-1)sp.className=sp.className.replace(' open','');
        else sp.className+=' open';
        setLbl();
      }
      setLbl();
      hd.setAttribute('tabindex','0');
      hd.addEventListener('click',toggle);
      hd.addEventListener('keydown',function(e){if(e.key==='Enter'||e.key===' '){e.preventDefault();toggle();}});
    })(sps[i]);
  }

  /* ── поиск ── */
  function initSearch(){
    var divider=book.querySelector('.army-divider');
    var bar=document.createElement('div');
    bar.className='army-search';
    bar.innerHTML='<span class="as-icon">⌕</span><input class="as-input" type="text" placeholder="Поиск по имени, фамилии или должности…" /><span class="as-count"></span><button class="as-clear" type="button" title="Очистить">✕</button>';
    (divider||body).parentNode.insertBefore(bar,(divider?divider.nextSibling:body));
    var input=bar.querySelector('.as-input');
    var countEl=bar.querySelector('.as-count');
    var clearBtn=bar.querySelector('.as-clear');
    function norm(s){return s.toLowerCase().replace(/ё/g,'е').replace(/\s+/g,' ');}
    function hdrOf(sp){var ch=sp.children;for(var j=0;j<ch.length;j++){if((' '+ch[j].className+' ').indexOf(' ipsSpoiler_header ')>-1)return ch[j];}return null;}
    function setOpen(sp,on){
      var isOpen=(' '+sp.className+' ').indexOf(' open ')>-1;
      if(on&&!isOpen)sp.className+=' open';
      if(!on&&isOpen)sp.className=sp.className.replace(/ open/g,'');
      var hd=hdrOf(sp);if(hd){var s2=hd.querySelector('span');if(s2)s2.textContent=on?'Свернуть':'Развернуть';}
    }
    var entries=[];
    var all=book.querySelectorAll('.ipsSpoiler');
    for(var i=0;i<all.length;i++){
      var sp=all[i];
      var t=sp.querySelector('.entry-title');
      if(!t)continue;
      var own=t;
      while(own&&own!==sp){own=own.parentElement;if(own&&(' '+own.className+' ').indexOf(' ipsSpoiler ')>-1)break;}
      if(own!==sp)continue;
      var prev=sp.previousElementSibling,banner=null,guard=0;
      while(prev&&prev.tagName==='P'&&guard++<4){
        if((' '+prev.className+' ').indexOf(' bk-photo ')>-1||prev.className==='bk-photo'){banner=prev;break;}
        prev=prev.previousElementSibling;
      }
      entries.push({el:sp,text:norm(sp.querySelector('.entry-title').textContent),banner:banner});
    }
    var marked=[];
    function clearSearch(){
      for(var i=0;i<marked.length;i++){
        var m=marked[i];
        m.el.className=m.el.className.replace(/ as-hit| as-path/g,'');
        if(m.forced)setOpen(m.el,false);
        if(m.banner)m.banner.className=m.banner.className.replace(/ ?as-keep/g,'');
      }
      marked=[];
      book.className=book.className.replace(/ searching/g,'');
      countEl.textContent='';
    }
    function run(){
      var q=norm(input.value).trim();
      bar.className='army-search'+(input.value?' has-value':'');
      clearSearch();
      if(q.length<2)return;
      book.className+=' searching';
      var hits=0;
      for(var i=0;i<entries.length;i++){
        var en=entries[i];
        if(en.text.indexOf(q)===-1)continue;
        hits++;
        var wasOpen=(' '+en.el.className+' ').indexOf(' open ')>-1;
        en.el.className+=' as-hit';
        if(!wasOpen)setOpen(en.el,true);
        marked.push({el:en.el,forced:!wasOpen,banner:en.banner});
        if(en.banner&&en.banner.className.indexOf('as-keep')===-1)en.banner.className+=' as-keep';
        var p=en.el.parentElement;
        while(p&&p!==book){
          if((' '+p.className+' ').indexOf(' ipsSpoiler ')>-1&&(' '+p.className+' ').indexOf(' as-hit ')===-1&&(' '+p.className+' ').indexOf(' as-path ')===-1){
            var pOpen=(' '+p.className+' ').indexOf(' open ')>-1;
            p.className+=' as-path';
            if(!pOpen)setOpen(p,true);
            marked.push({el:p,forced:!pOpen,banner:null});
          }
          p=p.parentElement;
        }
      }
      countEl.textContent=hits?('Найдено: '+hits):'Ничего не найдено';
    }
    var deb=null;
    input.addEventListener('input',function(){clearTimeout(deb);deb=setTimeout(run,140);});
    input.addEventListener('keydown',function(e){if(e.key==='Escape'){input.value='';run();input.blur();}});
    clearBtn.addEventListener('click',function(){input.value='';run();input.focus();});
  }

  /* ── запуск ── */
  var failTimer=setTimeout(function(){showError('Не удалось загрузить данные Книги Почёта. Обновите страницу.');},BK_TIMEOUT);
  function loadFrom(i){
    if(i>=SOURCES.length)return Promise.reject(new Error('все источники недоступны'));
    return fetch(SOURCES[i],{cache:'no-store'})
      .then(function(r){if(!r.ok)throw new Error('http '+r.status);return r.text();})
      .catch(function(e){return loadFrom(i+1);});
  }
  loadFrom(0)
    .then(function(text){
      clearTimeout(failTimer);
      var n=render(parseCSV(text));
      initSpoilers();
      initSearch();
      hideLoader(function(){
        book.className=book.className.replace(' bk-loading','')+' bk-loaded';
      });
      if(window.console)console.log('Книга Почёта: загружено '+n+' военнослужащих');
    })
    .catch(function(e){
      clearTimeout(failTimer);
      showError('Не удалось загрузить данные Книги Почёта. Проверьте доступ к таблице и обновите страницу.');
    });
})();

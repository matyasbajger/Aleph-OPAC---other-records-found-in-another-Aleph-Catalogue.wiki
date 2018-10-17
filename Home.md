# Aleph-OPAC - other records found in another Aleph Catalogue

## Introduction
For cooperating libraries, both with ALEPH system, their OPAC is enriched with link to another Aleph OPAC with number of records found according to user's query in another (remote) catalogue. This tip to another OPAC can be added to short results page, as well as to "nothing found" pages for simple search.

Example in short results page:

![](https://github.com/matyasbajger/Aleph-OPAC---other-records-found-in-another-Aleph-Catalogue/blob/master/not-found-example.jpg)

## Requirements
Aleph version 18-23, X-Server

## Workflow
User's query is taken from Aleph OPAC placeholders to Javascript variables. Using AJAX (asynchronyous HTTP) another - remote ALEPH is queries, if contains records relative to the query. This can be done directly from user's device by Javascript, if X-Server find function is free open on Internet. Otherwise, admin can set redirection from Javascript through home Aleph server, which must be set as accessible/allowed to remote X-server service find.
If X-Server returns some results (non-zero), script fills the determined place (div element) with information that some records are to be found in another catalogue together with link to this search in the remote OPAC.

## Implementation

### 1. Short results page
To web/opac template `short-tail` add an empty element, where results - info and link to remote OPAC will be added:

`<div id="jinyAleph-el" ></div> <!--na toto misto se vlozi prolink na jiny katalog Aleph-->`

Somewhere after, add javascript search the remote Aleph and constructing info to html page. See comments in the script below 
<script type="text/javascript">
//metoda pro sklonovani podstatneho jmena za cislem, napr. 1 zaznam, 2 zaznamy, 5 zaznamu
//   prvni parametr je pro jednotne cislo - cislovku 1 (napr. "zaznam", "exemplar")
//   druhy parametr je pro cisla 2-4, tj. tvar v akuzativu-4.padu (napr. "zaznamy", "exemplare")
//   treti parametr je pro cisla 5 a vic nebo 0, tj. genitiv-2.pad (napr. "zaznamu", "exemplaru")
Number.prototype.sklonovaniCisla=function(tvar1, tvar2_4, tvar05_ ) {
   var dolar=String.fromCharCode(36);
   for ( var i=0; i<arguments.length; i++) { if (typeof  arguments[i] == 'undefined' ) arguments[i]=''; }
   return this.toString().replace(new RegExp('^([\-]*1)'+dolar),dolar+'1 '+tvar1).replace(new RegExp('^([\-]*[234]{1})'+dolar),dolar+'1 '+tvar2_4).replace(new RegExp('^([\-]*[056789]{1}[0-9]*)'+dolar),dolar+'1 '+tvar05_).replace(new RegExp('^([\-]*[1234]{1}[0-9]+)'+dolar),dolar+'1 '+tvar05_).replace(new RegExp('^([\-]*[0-9]+)[\.,]{1}([0-9]+)'+dolar),dolar+'1,'+dolar+'2 '+tvar05_);
   }
//totez jako vyse, pokud by na vstupu byla promenna typu string
String.prototype.sklonovaniCisla=function(tvar1, tvar2_4, tvar05_ ) {
   if ( parseFloat(this) ) { return parseFloat(this).sklonovaniCisla(tvar1, tvar2_4, tvar05_); }
   else { console.log ('sklonovaniCisla error: '+this+' is not a number'); return this;}
   }

//funkce pro prepracovani vstupniho dotazu na CCL pro X-server 
function processSearchTerm ayu(search_term) {
   search_term=search_term.replace(/[A-Z]{3}/g,''); //odstrani kody CCL (WRD,SUB etc.)
   search_term=search_term.replace(/[a-z]*[0-9]{5,20}/g,''); //odstrani kody CCL (WRD,SUB etc.)
   //specifikum pro osu, svkos - odstrani kody tezauru    search_term=search_term.replace(/tezou|czenas/g,'');
   search_term=search_term.replace(/\(/g,'').replace(/\)/g,'').replace(/=/g,'').replace(/^[\s]+/,'').replace(/,/g,'').replace(/&#39;/g,'\'');
   return search_term;
   }

//zakladni funkce pro volani x-serveru druheho alephu a zobrazeni
function jinyAlephApi  (target_request) {
   if ( typeof lang=='undefined' ) { var lang='cze';}
   var target_cat="aleph.osu.cz"; //NASTAVIT - DNS ciloveho alephu
   var target_base="OU_KATALOG";  //NASTAVIT - baze v cilovem alephu
   var redir_cgi="/cgi-bin/redir.cgi?redd=";  //NASTAVIT - relativni url cesta k cgi skriptum
         //je potreba pokud x-server neni pristupny volne, ale jen z urcite IP, pak je treba povolit pro aleph server druhe knihovny
         //pokud se necha prazdne "", nebude redir pouzivat
   //NASTAVIT - zde uvest jmeno prislusneho druheho aleph katalogu, lze take pridat jeho logo
   if ( lang=='cze' ) { var target_show_text=" katalogu <img src=\"&icon_path/ou-logo.gif\" border=\"0\">Univerzitní knihovny Ostravské univerzity ";
        var Tzaznam=new Array('záznam','záznamy','záznamů'); var Tnajdete=' najdete v ';}
   else if ( lang=='eng' ) { var target_show_text=" catalogue of <img src=\"&icon_path/ou-logo.gif \" border=\"0\">University Of Ostrava Library";
        var Tzaznam=new Array('record','records','records'); var Tnajdete=' found in ';}
   target_request = encodeURIComponent(target_request.replace(/&quot;/g,"\""));
   var xmlDoc=0;
   var ht_protokol = 'http';
   if ( target_request.indexOf('=SET%3D')==-1 ) {
      var ht_request = createXMLHttpRequest();
       if (ht_request != null) {
       if ( redir_cgi != '' ) {var htxml_uri = redir_cgi+encodeURIComponent(ht_protokol+'://'+target_cat+'/X/?op=find&request='+target_request+'&b'+'ase='+target_base);}
       else {var htxml_uri = ht_protokol+'://'+target_cat+'/X/?op=find&request='+target_request+'&b'+'ase='+target_base;}
       ht_request.open('GET',htxml_uri,true);
       ht_request.send();
       ht_request.onreadystatechange=function () {
         if(ht_request.readyState==4 && ht_request.status==200 ) {
         var htResp =  ht_request.responseText;
         if (window.DOMParser) { var parser=new DOMParser();  var htXresp = parser.parseFromString(htResp,"text/xml");}
         else { var htXresp=new ActiveXObject("Microsoft.XMLDOM"); htXresp.async=false; htXresp.loadXML(htResp);}
         if ( htXresp.getElementsByTagName('error').length > 0 )  { console.log ('Jiny Aleph Katalog X-Server API '+htxml_uri+' ERROR   '+htXresp.getElementsByTagName('error')[0].childNodes[0].nodeValue ); document.getElementById('jinyAleph-el').style.display='none'; return null;}
         if ( htXresp.getElementsByTagName('no_records').length==0 ) { console.log ('Jiny Aleph Katalog X-Server API '+edsApiBack+' ERROR - no_records element missing in response' ); document.getElementById('jinyAleph-el').style.display='none'; return null;}
         var jinyAlephHits = htXresp.getElementsByTagName('no_records')[0];
         jinyAlephHits = parseInt(jinyAlephHits.childNodes[0].nodeValue);
         if ( jinyAlephHits>0 && document.getElementById('jinyAleph-el') ) {
            document.getElementById('jinyAleph-el').innerHTML = "<li>"+jinyAlephHits.sklonovaniCisla(Tzaznam[0],Tzaznam[1],Tzaznam[2]) + Tnajdete + "<a href=\""+ ht_protokol+"://"+target_cat+"/F/?func=find-c&ccl_term="+target_request+"&local_base="+target_base+"\" target=\"_blank\">"+target_show_text+"</a></li>";
            }
         }
       }
      }
     }
   }


if ( '$1100'.indexOf('=SET%3D')==-1 ) { //pokud uzivatel hleda pomoci zpresnit, filtrovat a dotaz odkazuje na predchozi hledani, jiz nelze pouzit
   jinyAlephApi ('$1100');
   }

</script>

-------------------

2. PRIDANI DO STRANEK, KDY SE NIC NENAJDE
u jednoslovnych je to find-b-list* u viceslovnych find-b-permute*


Do "hlavicek" techto sablon 
  >find-b-list-head
  >find-b-permute-head
pridat kamkoli, treba hned na zacatek, nacteni dotazu z alephovskych placeholderu do promennych jacascriptu:
  
<script type="text/javascript">var request_notfound="$0100";var request_ccl_code="$0200";</script>

Do -tail sablon
  >find-b-list-tail
  >find-b-permute-tail
pak dat stejny kod - skript jako je vyse pro short-tail, akorat volani funkce jinyAlephApi bude obsahovat


>www_f_cze/find-b-permute-tail
zde nutno kdekoli, treba hned na zacatek, pridat nacteni hledaneho terminu z aleph placeholderu do javascript promenne>

<script type="text/javascript">var request_notfound="$0100";var request_ccl_code="$5000";</script>



Do "tail" sablon :
  >www_f_cze/find-b-list-tail
  >www_f_cze/find-b-permute-tail
  
pridat stejne jvascript funkci
   function jinyAlephApi  (....
jako vyse do short-tail
a za to volani teto funkce

   var target_request=request_ccl_code+"=("+request_notfound+")";
   if ( target_request.indexOf('=SET%3D')==-1 ) {
      jinyAlephApi( target_request );
      }

     



----------------------
Pokud x-server Api neni otevreno volne do internetu, musi Javascripty pouzit presmerovani pres domovsky aleph server.
Zde reseno cgi skriptem, ktery muze mit podobu:

> $httpd_root/cgi-bin/redir.cgi

#!/bin/sh
echo ""
curl -s $WWW_redd


>>>musi byt spustitelne (tj. chmod +x $httpd_root/cgi-bin/redir.cgi) 


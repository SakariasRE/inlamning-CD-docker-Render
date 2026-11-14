Jag gjorde en enkel app för att hantera uppgifter. Jag döpte den även till Uppgifter, jag kom inte på något bättre. ¨
Användaren kan lägga till, ta bort och markera uppgifter som färdiga. Det visas också statistik över uppgifterna och hur många som är färdiga. Uppgifterna sparas i localstorage så ingen databas behövs.

Tekniker:

React för att bygga gränssnittet
Vite som utvecklingsverktyg och att bygga appen
TypeSCript för typkontroll och hjälp til att upptäcka fel
React router för att navigera mellan sidorna
Express till servern för appen och health endpoint
Docker paketerar appen så att den kan köras i en container
Github Actions bygger och kontrollerar appen automatiskt
Render för att publicera appen

Jag valde att bygga med React och Vite för att det är enkelt att komma igång med och det passar bra med mindre webbapplikationer. Om det hade varit ett större projekt hade jag nog valt next.js istället för jag tycker next.js är mer gjort för det och inte mindre appar som den här.


Kör appen lokalt:

Installera beroenden med npm install

starta utvecklingsservern med npm run dev och öppna adressen som visas i terminalen


Köra produktionsversionen:

bygg appen med npm run build

starta servern med npm start och så kan du öppna den på localhost:3000


Miljövariabler:

Projektet använder miljövariabler för att skilja mellan konfiguration och applikationskods.

Exempel:
VITE_APP_TITLE=Uppgifter (Utveckling)
PORT=3000

VITE_APP_TITLE användes för att styra namnet som visas i applikationen och PORT användes för att bestämma vilken port servern ska lyssna på. Servern läser variablen från sin körmiljö.
I produktion används standardnamnet Uppgifter om VITE_APP_TITLE inte är angiven vid bygget. Lokala .env filer ignoreras av Git eftersom hemliga värden inte ska sparas direkt i koden eller laddas upp på Github.'

Variabler som börjar med VITE_ byggs in i klientkoden och ska därför inte innehålla hemligeheter.

På render konfigureras serverns miljövariabler i Enviorment inställningar och GitHub Actions använder en repository secret för Render Deploy Hook.

Docker:

projektet innehåller en Dockerfile och en .dockerignore

Bygg docker imagen med docker build -t uppgifter .

starta en container med docker run --rm -p 3000:3000 uppgifter
du kan öppna appen på localhost:3000

Docker använder node.js, installerar beroenden, bygger react applikationen och startar express servern,
.dockerignore hindrar bland annat node_modules, dist och lokala miljöfiler från att kopieras in i docker bygget.

Loggning och övervakning:

express servern använder console.info() för vanliga händelser och consooe.error () för fel.

Exempel på loggar är "servern startade på port 3000", "Health check genomför" och "Ett testfel inträffade".
Endpointen /health returnerar ett JSON svar med serverns status och uptime.
För att testa felloggningen finns endpointen /api/error-demo som returnerar status 500 och skriver ett felmeddelande i loggarna.
På render kan loggarna granskas under logs och render använder /health för att kontrollera att applikationen svarar

Felsökning:

Om applikationen inte startar kontrollerar jag först Render Logs och statusen för den senaste deployen. Om bygget misslyckas kontrollerar jag GitHub Actions för att se vilket steg som har fått fel. Jag kan också testa npm run build och docker build lokalt för att se om det fungerar. Om Render inte kan starta servern kontrollerar jag att rätt port används och att /health fungerar.

CI/CD med GitHub Actions och Render:

Jag har gjort ett workflow som körs automatiskt när jag pushar ny kod till main på GitHub. Worflowet hämtar först koden och installerar Node.js och alla beroenden sen bygger det React appen med npm run build och Docker imagen med docker build. Om båda byggena lyckas skickas ett anrop till Render via Deploy Hook som startar en ny deploy.
Jag stängde av auto deploy på Render för att jag vill att GitHub Actions ska styra när appen publiceras.
Deploy Hook adressen är sparad som en GitHub Secret med namnet RENDER_DEPLOY_HOOK_URL så att den inte ligger direkt i koden.

Om ett av byggstegen skulle misslyckas stoppas workflowet och ingen ny deployment startas.

Arkitektur:

GitHub
    |
    v
GitHub Actions
    |- npm ci
    |- npm run build
    |- docker build
    v
Render Deploy Hook
    |
    v
Render
    |
    v
Express och React
    |
    v
Webbläsaren
    |
    v
LocalStorage

Drift och Kostnader:

Jag valde Renders gratisplan eftersom appen inte behöver så mycket resurser, det är ett skolprojekt och helt ärligt så har jag inte pengar till att betala Render för det här just nu.

Det som kan påverka kostnaden är bland annat hur mycket trafik appen får och hur mycket CPU och Ram som kan behövas. Det skulle också kunna kostas mera om jag skulle behöva en databas eller en kraftfullare server.
Jag håller nere resursanvändningen genom att ha en enkel Express server och att anväda localStorage istället för en databasw.
En nackdel med gratisplanen är dock att servern kan gå i viloläge när den inte används och då kan det ta lite längre tid att öppna appen igen.

Begränsningar och skalning:

En begränsning med appen är att uppgifterna bara sparas i användarens webbläsare och om man öppnar appen på en annan dator så finnsi nte samma uppgifter där.
Om jag skulle vilja utveckla appen vidare så hade jag lagt till en databas och inloggning så att användarna kan komma åt sina uppgifter från flera enheter. Om appen skulle få många användare hade jag kunnat uppgradera servern på Render eller använda flera instanser.

Länkar:

https://inlamning-cd-docker-render.onrender.com/

https://github.com/SakariasRE/inlamning-CD-docker-Render

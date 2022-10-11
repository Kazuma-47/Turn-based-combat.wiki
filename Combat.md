### Combat
In het spel zal en [vijanden](wiki/Spelers-en-Vijanden) tegenkomen en in de combat fase van het spel belanden.

![image of the combat scene](https://cdn.discordapp.com/attachments/398462594480078859/1028945935260196936/unknown.png)
<br><br>

### essentiële objecten:
In de scene zijn er 3 belangrijke objecten die aanwezig moeten zijn: <br>
![scene hierarchy](https://cdn.discordapp.com/attachments/398462594480078859/1028954358508945438/unknown.png) <br>
1.[UI](#UI)<br>
2.[Entity Spawner](#EntitySpawner)<br>
3.[Game Manager](#GameManager)<br>


<a name = "UI"></a>
#### UI
Op het UI object zitten er 2 components: <br><br>
![UI Object](https://cdn.discordapp.com/attachments/398462594480078859/1028962234577190922/unknown.png)<br>
|||
| ----------- | ----------- |
| Component |Function |
| UI Manager | De UI manager zorgt ervoor dat alle UI elementen die de speler moet zien bv het attack menu en het main keuze menu. |
| Healthbar Manager | Zorgt dat de healthbars in de scene worden aangepast aan de speler en vijands levends punten. |
<br>

<a name = "EntitySpawner"></a>
#### entity spawner
![entity spawner object](https://cdn.discordapp.com/attachments/398462594480078859/1028973894767489066/unknown.png)<br><br>
Het doel van dit object is de informatie ophalen en de speler en vijanden spawnen die aan het gevecht moeten meedoen.
moet slots als locaties waar enemies kunnen spawnen, base entity als basis voor beide enemies en speler en de player slot als als vaste plek voor de speler. 

<a name = "GameManager"></a>
#### Game Manager
![turn manager](https://cdn.discordapp.com/attachments/505553776523083777/1028977620622258226/unknown.png)
|||
| ----------- | ----------- |
| Component |Function |
| Turn Manager | De turn manager script zorgt ervoor dat de speler en vijanden van beurt kunnen wisselen |
| Enemy Ai | een algemeen script dat de keuzes van de vijanden kunnen |
| Attack input | nadat de speler of vijand een keuze heeft gemaakt gaat de keuze door naar attack input en word het daar uitgevoerd |
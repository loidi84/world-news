# World News Build Progress

## Status
- **Completed Eras:**
  - **1987:** June to December (all 7 months complete)
  - **1988:** January to December (all 12 months complete)
  - **1989:** January to December (all 12 months complete)
  - **1990:** January to December (all 12 months complete)
  - **1991:** January to December (all 12 months complete)
  - **1992:** January to December (all 12 months complete, added 20/12/2026)
  - **1993:** January to December (all 12 months complete, added 20/12/2026)
  - **1994:** January to December (all 12 months complete, added 20/12/2026)
  - **1995:** January to December (all 12 months complete, added 20/12/2026)
  - **1996:** January to December (all 12 months complete; Jan–Sep and Dec added 20/12/2026 alongside the Oct/Nov pilots)
  - **1997:** January to December (all 12 months complete, added 21/12/2026)
  - **1998:** January to December (all 12 months complete)
  - **Pilots & Samples:** 1996-10, 1996-11
- **Total Archive Size:** 139 fully validated monthly datasets complete with **World News, Full Triple Charts (Music, Games & Cinema Box Office), and Gaming Spotlight** tabs.
- **Offline Bundle:** `data/bundle.js` dynamically compiled and up to date with all 139 months.
- **Validators:** `scripts/validate.ps1` passing with 0 errors and 0 warnings.
- **UI Features:**
  - Persistent Reading Position Memory & App Info: Automatically saves and restores your current Year, Month, Tab (`News`, `Gaming`, `Charts`, `★ Saved`), Page number, Wrestling filter state, and Scroll position in `localStorage` (`world_news_state`) so reopening the app resumes right where you left off. Settings now displays the live App Version (`v2.7`), your current saved place, and a `Check for Updates & Reload` button.
  - Adjustable Story Text Size (Accessibility): Added dynamic text size scaling with 5 comfortable reading levels (85% Compact, 100% Default, 115% Large, 130% Larger, 150% Largest). Features a quick-cycle `aA` button on the top navigation bar, plus detailed stepper buttons (`A-` / `A+`), dropdown selector, and live preview in Settings (⚙), with persistent `localStorage` saving.
  - Responsive Single-Row Top Bar: Removed the redundant top "Page 2" button so the 4 tabs (`News`, `Gaming`, `Charts`, `★ Saved`) and tool icons (`🌙 / ☀️` Theme, `aA` Font Size, and `⚙` Settings) sit cleanly on a single row across all mobile screen sizes without wrapping onto an awkward extra line.
  - Interactive In-Article Page Pill: Replaced the static `PAGE 1 OF 2` badge in the newspaper header with an interactive button (`PAGE 1 OF 2 →` on page 1, `← PAGE 2 OF 2` on page 2) featuring tactile hover/active feedback and red arrow indicator, allowing 1-tap page turning right where the eye naturally lands.
  - Swipe Gestures to Turn Pages: Natural mobile touch swipe left/right to turn pages in News or flip forward/backward across months.
  - 100% Offline PWA (Service Worker): `sw.js` (v7) uses Network-First for HTML (so updates arrive immediately when online) and pre-caches the app shell, PNG/SVG icons, and root `bundle.js` for instant offline browsing on mobile devices.
  - Cinema Box Office Top 3: Charts tab features verified UK cinema box office across all 69 months alongside singles and video game charts, complete with links to film articles and YouTube trailers.
  - Wrestling Story Tag & Chronicle Filter: Dedicated `🤼 Wrestling Only` toggle in the News header (or via the `WRESTLING` story tag). If a month has no wrestling event, it offers direct 1-tap navigation to the nearest previous and next historical pay-per-views.
  - Favorites / Scrapbook: Star button (`☆ Save`) on every news story and gaming spotlight to pin favorite moments to a dedicated `★ Saved` scrapbook stored in `localStorage`, complete with 1-click jump-back links.
  - Dark Mode: Quick toggle (`🌙 / ☀️`) in control bar, settings dropdown (System / Light / Dark), custom dark paper palette (`--paper: #222226`, `--paper-ink: #f0ede6`), dynamic mobile `<meta name="theme-color">` sync, and `localStorage` persistence.
  - Cleaned Settings: Removed obsolete "Edition" dropdown and dummy "Export EPUB" placeholder.
  - Editorial Topic Badges: Replaced generic "RESEARCHED" tag with actual newspaper section slugs (`POLITICS`, `FILM & TV`, `MUSIC`, `GAMES`, `WRESTLING`, etc.).
  - Topic Controls: Simple On / Off toggles in Settings for each topic with `localStorage` persistence.
  - Dynamic Date Dropdowns: Year dropdown dynamically populates from available data (`1987, 1988, 1989, 1990, 1991, 1992, 1993, 1994, 1995, 1996, 1997, 1998`). Selecting a year dynamically filters the Month dropdown to only populated months (e.g. 1987 shows June–December; 1988, 1989, 1990, 1991, and 1998 show all 12 months). Month-to-month arrow buttons (`←` / `→`) retain normal calendar stepping.
  - Link Deduplication: Automatically suppresses redundant "Source" links when the source is Wikipedia (linking directly to the Wikipedia article instead), while displaying "Source ↗" for external citations (e.g. BBC, Official Charts, archives).

## Completed Months (139 total)
| Month | Status | Stories | Charts | Spotlight Game | Notes |
|-------|--------|---------|--------|----------------|-------|
| 1987-06 | Done | 7 | 2 | *Barbarian: The Ultimate Warrior* | Honky Tonk Man IC title, Thatcher 3rd win, Predator, Reagan Berlin wall, Star Trekkin' |
| 1987-07 | Done | 7 | 2 | *Paperboy* | First WarGames, 5 Billion Day, Taiwan martial law, RoboCop, Madonna #1 |
| 1987-08 | Done | 7 | 2 | *Street Fighter* (Arcade) | Flight 255 survivor, Rudolf Hess death, Hungerford, Rick Astley debut, Bad |
| 1987-09 | Done | 5 | 2 | *Renegade* | Randy Savage King of Ring, Goiania disaster, Montreal Protocol, Star Trek TNG |
| 1987-10 | Done | 6 | 2 | *PC Engine / Turbografx-16* | Mega Powers form, Great Storm (Michael Fish), Bee Gees #1, Black Monday, Grand Prix Simulator |
| 1987-11 | Done | 6 | 2 | *Joe Blade* | Enniskillen, T'Pau #1, King's Cross fire, Planes Trains Automobiles, Survivor Series |
| 1987-12 | Done | 7 | 2 | *Mega Man* | INF Treaty, First Intifada, Final Fantasy, Out Run #1, Pet Shop Boys Xmas #1, Dona Paz |
| 1988-01 | Done | 6 | 2 | *Platoon* | Perestroika, Chiang death, Belinda Carlisle #1, First Royal Rumble, Australian Bicentenary |
| 1988-02 | Done | 8 | 3 | *R-Type* | Hogan vs Andre, Red Dwarf, Eddie the Eagle, Kylie #1 |
| 1988-03 | Done | 6 | 2 | *Target: Renegade* | Operation Flavius, Milltown Cemetery, Corporals killings, Aswad #1, WrestleMania IV |
| 1988-04 | Done | 5 | 2 | *Super Mario Bros. 2* | Geneva Accords, Totoro / Fireflies, Pet Shop Boys Heart #1, Aloha Flight 243, Celine Dion Eurovision |
| 1988-05 | Done | 5 | 2 | *Wasteland* | Wimbledon Crazy Gang FA Cup, Soviet Afghan exit, Wet Wet Wet #1, Section 28, Reagan Moscow summit |
| 1988-06 | Done | 5 | 2 | *Bionic Commando* | Mandela 70th Birthday, Bros #1, Roger Rabbit, Van Basten Euro 88 volley, Rambo III |
| 1988-07 | Done | 5 | 2 | *The New Zealand Story* | Iran Air 655, Piper Alpha, Die Hard premiere, Glenn Medeiros #1, Flair vs Luger Great American Bash |
| 1988-08 | Done | 5 | 2 | *Super Team Games* | Burma 8888, Zia-ul-Haq plane crash, Iran-Iraq ceasefire, Yazz Acid House #1, SummerSlam Mega Powers |
| 1988-09 | Done | 5 | 2 | *RoboCop* (Ocean) | Seoul Olympics, Hollies Miller Lite #1, Ben Johnson doping scandal, Discovery Return to Flight, Daley Thompson |
| 1988-10 | Done | 5 | 2 | *Sega Mega Drive / Genesis* | Chile NO plebiscite, Sinn Fein broadcast ban, Enya Orinoco Flow #1, Operation Wolf |
| 1988-11 | Done | 5 | 2 | *Ultima V: Warriors of Destiny* | Morris worm, George Bush election win, Buran space shuttle, Robin Beck Coke #1, Survivor Series Mega Powers |
| 1988-12 | Done | 5 | 2 | *Ghouls 'n Ghosts* | Spitak Armenia earthquake, Clapham rail crash, Cliff Richard Xmas #1, Lockerbie Pan Am 103, Operation Wolf #1 |
| 1989-01 | Done | 6 | 2 | *Populous* | George H.W. Bush inauguration, Big John Studd Royal Rumble, Ted Bundy execution, Kylie Minogue #1, Polish Round Table |
| 1989-02 | Done | 6 | 2 | *Strider* (Arcade) | Mega Powers Explode (NBC), Soviet withdrawal from Afghanistan, Rushdie Satanic Verses fatwa, Marc Almond & Gene Pitney #1 |
| 1989-03 | Done | 6 | 2 | *SimCity* | Tim Berners-Lee WWW proposal, Exxon Valdez oil spill, Madonna Like a Prayer, Australian solar geomagnetic storm |
| 1989-04 | Done | 6 | 2 | *Game Boy* (Nintendo) | WrestleMania V (Hulkamania rules again), Hillsborough disaster, Hu Yaobang death (Tiananmen sparks) |
| 1989-05 | Done | 6 | 2 | *Wonder Boy III: The Dragon's Trap* | Iron Curtain fence cut in Hungary, Flair vs Steamboat WrestleWar trilogy climax, Tiananmen martial law |
| 1989-06 | Done | 6 | 2 | *Tetris* (Game Boy) | Tiananmen Square crackdown, Polish Solidarity election triumph, Tim Burton Batman, Jason Donovan #1 |
| 1989-07 | Done | 6 | 2 | *Prince of Persia* | Great American Bash (Flair vs Funk), Jive Bunny #1, Soyuz TM-8, Barksdale plane crash |
| 1989-08 | Done | 6 | 2 | *North & South* (Infogrames) | Voyager 2 Neptune flyby, Baltic Way human chain, SummerSlam (Hogan & Beefcake vs Savage & Zeus) |
| 1989-09 | Done | 6 | 2 | *Castlevania III: Dracula's Curse* | Blackline / Pan-European Picnic border opening, Black Box Ride on Time #1, Hurricane Hugo |
| 1989-10 | Done | 6 | 2 | *Space Quest III: The Pirates of Pestulon* | Loma Prieta World Series earthquake, Halloween Havoc Thunderdome, Nigel Lawson resigns, Jive Bunny #1 |
| 1989-11 | Done | 6 | 2 | *Super Mario Land* | Fall of the Berlin Wall (9 Nov), Velvet Revolution in Prague, Survivor Series Hulkamaniacs |
| 1989-12 | Done | 6 | 2 | *Golden Axe* (Arcade) | Romanian Revolution (Ceaușescu fall), US invasion of Panama (Operation Just Cause), Starrcade Future Shock |
| 1990-01 | Done | 5 | 2 | *Golden Axe* (Mega Drive) | Manuel Noriega surrender, Royal Rumble (Hogan/Warrior standoff), Burns' Day storm, Sinéad O'Connor #1 |
| 1990-02 | Done | 5 | 2 | *Dragon Quest IV* | Nelson Mandela released, Buster Douglas KOs Mike Tyson, Pale Blue Dot photo, Beats International #1 |
| 1990-03 | Done | 5 | 2 | *Turrican* (Rainbow Arts) | Poll Tax riots in Trafalgar Square, Lithuania declares independence, Namibia independence, Snap! The Power #1 |
| 1990-04 | Done | 5 | 2 | *Final Fantasy III* | WrestleMania VI (Ultimate Challenge), Hubble Space Telescope launch, Twin Peaks premiere, Madonna Vogue #1 |
| 1990-05 | Done | 5 | 2 | *Kick Off 2* | Yemeni unification, Boris Yeltsin elected, Capital Combat (RoboCop rescues Sting), Adamski & Seal Killer #1 |
| 1990-06 | Done | 5 | 2 | *Super Mario Bros. 3* (Western) | Italia '90 kickoff (Cameroon shocks Argentina), Total Recall, New Order World in Motion #1, Elton John #1 |
| 1990-07 | Done | 6 | 2 | *Metal Gear 2: Solid Snake* (MSX2) | Italia '90 semi-final (Gazza's tears), Three Tenors debut, Great American Bash (Sting wins title), Roger Waters Wall in Berlin |
| 1990-08 | Done | 6 | 2 | *Dr. Mario* (NES/GB) | Iraqi invasion of Kuwait, UN sanctions (Res 661), Operation Desert Shield, Turtle Power #1, SummerSlam steel cage |
| 1990-09 | Done | 5 | 2 | *Wing Commander* (PC DOS) | Fresh Prince of Bel-Air premiere, Two Plus Four Agreement (German treaty), Goodfellas release, The Joker #1 |
| 1990-10 | Done | 5 | 2 | *The Secret of Monkey Island* | Official German Reunification, Ghost UK release, Mikhail Gorbachev Nobel Peace Prize, Show Me Heaven #1 |
| 1990-11 | Done | 6 | 2 | *Super Mario World* (SFC) | Super Famicom launch in Japan, Margaret Thatcher resigns after 11 years, Undertaker debut at Survivor Series |
| 1990-12 | Done | 6 | 2 | *Commander Keen: Vorticons* | Channel Tunnel breakthrough under seabed, Home Alone UK release, Lech Wałęsa wins presidency, Tim Berners-Lee 1st WWW site |
| 1991-01 | Done | 5 | 3 | *Speedball 2: Brutal Deluxe* | Iron Maiden #1, January Events Lithuania, Desert Storm air campaign, Royal Rumble (Slaughter title), Siad Barre ousted |
| 1991-02 | Done | 5 | 3 | *Lemmings* | Downing Street mortar attack, Lemmings released, Bart Simpson #1, WrestleWar (WarGames), Liberation of Kuwait |
| 1991-03 | Done | 8 | 3 | *Street Fighter II* | WrestleMania VII, Poll Tax scrapped, Birmingham Six, Clash #1 |
| 1991-04 | Done | 5 | 3 | *Eye of the Beholder* | Georgia independence, Tottenham FA Cup semi-final (Gazza free kick), Hubble 1st anniversary, Chesney Hawkes #1, Bangladesh cyclone |
| 1991-05 | Done | 5 | 3 | *Turrican II: The Final Fight* | Édith Cresson 1st French female PM, Tottenham win FA Cup, WCW SuperBrawl I, Rajiv Gandhi assassination, Red Star Belgrade European Cup |
| 1991-06 | Done | 5 | 3 | *Sonic the Hedgehog* | Boris Yeltsin elected Russian president, Mount Pinatubo eruption, South Africa repeals apartheid act, Sonic the Hedgehog launch, Slovenia/Croatia independence |
| 1991-07 | Done | 5 | 3 | *Final Fantasy IV* | Warsaw Pact dissolved, Michael Stich wins Wimbledon, Bryan Adams begins 16-week #1 run, WCW Great American Bash (Luger wins title), START I signed |
| 1991-08 | Done | 5 | 3 | *Road Rash* | Tim Berners-Lee publishes WWW on Usenet, August Coup in Moscow (Yeltsin on tank), Coup collapses & CPSU banned, Ukraine independence, SummerSlam 1991 (Match in Heaven) |
| 1991-09 | Done | 5 | 3 | *Another World* | Baltic states independence & Leningrad renamed Saint Petersburg, Ric Flair debuts in WWF with Big Gold Belt, Ötzi the Iceman discovered, Nirvana releases Nevermind, Haitian coup d'état |
| 1991-10 | Done | 5 | 3 | *Sid Meier's Civilization* | Anita Hill testimony, Luby's massacre, WCW Halloween Havoc (Chamber of Horrors), Minnesota Twins World Series, Madrid Peace Conference |
| 1991-11 | Done | 5 | 3 | *The Legend of Zelda: A Link to the Past* | Robert Maxwell dies at sea, Vic Reeves Dizzy #1, Zelda: A Link to the Past Japan launch, Freddie Mercury passes away, Survivor Series (Undertaker 1st title) |
| 1991-12 | Done | 5 | 3 | *Monkey Island 2: LeChuck's Revenge* | Belovezha Accords (CIS formed), Maastricht Treaty agreed, Queen Bohemian Rhapsody returns to #1, Gorbachev resigns & USSR dissolves, WCW Starrcade Battlebowl |
| 1992-01 | Done | 8 | 3 | *WWF WrestleMania* | teebane bombing, flair wins royal rumble, wrexham beat arsenal, first exoplanets, goodnight girl number one |
| 1992-02 | Done | 10 | 3 | *James Pond 2: Codename: RoboCod* | maastricht treaty signed, tyson convicted, klf brit awards, stay number one, superbrawl ii |
| 1992-03 | Done | 8 | 3 | *QuackShot Starring Donald Duck* | election called, cricket world cup final, silence of the lambs oscars, michelangelo virus, yorks separate |
| 1992-04 | Done | 12 | 3 | *Desert Strike: Return to the Gulf* | wrestlemania viii, major wins election, snes uk launch, freddie mercury tribute, los angeles riots |
| 1992-05 | Done | 10 | 3 | *Wolfenstein 3D* | wolfenstein 3d, endeavour maiden flight, liverpool fa cup, mansell san marino, wrestlewar wargames |
| 1992-06 | Done | 8 | 3 | *Sensible Soccer* | earth summit, abba esque number one, diana her true story, england out euro 92, beach blast draw |
| 1992-07 | Done | 6 | 3 | *Taz-Mania* | vader great american bash, batman returns box office, john smith labour leader, barcelona olympics open, aint no doubt number one |
| 1992-08 | Done | 9 | 3 | *Super Mario Kart* | christie 100m gold, premier league kicks off, mansell world champion, summerslam wembley, rhythm is a dancer |
| 1992-09 | Done | 8 | 3 | *Championship Manager* | black wednesday, championship manager, ebeneezer goode number one, flair regains wwf title, classic fm launches |
| 1992-10 | Done | 7 | 3 | *Mortal Kombat* | mortal kombat arcades, bret hart wwf champion, pit closures, amiga 1200, sleeping satellite |
| 1992-11 | Done | 7 | 3 | *Sonic the Hedgehog 2* | clinton elected, windsor castle fire, sonic 2, hoxne hoard, survivor series |
| 1992-12 | Done | 7 | 3 | *Dune II: The Building of a Dynasty* | charles diana separate, first text message, whitney number one, thames tv ends, wwf slam jam |
| 1993-01 | Done | 10 | 3 | *Super Mario Land 2: 6 Golden Coins* | raw debuts, velvet divorce, braer oil spill, clinton inaugurated, audrey hepburn dies |
| 1993-02 | Done | 9 | 3 | *Star Fox (Starwing)* | star fox, james bulger, unemployment three million, wtc bombing, waco siege begins |
| 1993-03 | Done | 8 | 3 | *Kirby's Adventure* | warrington bombing, lamont budget vat fuel, unforgiven oscars, oh carolina, kirbys adventure |
| 1993-04 | Done | 9 | 3 | *The 7th Guest* | wrestlemania ix, bishopsgate bombing, the 7th guest, grand national void, waco siege ends |
| 1993-05 | Done | 7 | 3 | *Star Wars: X-Wing* | man utd champions, clarke chancellor, five live number one, newbury by election, indecent proposal |
| 1993-06 | Done | 10 | 3 | *The Legend of Zelda: Link's Awakening* | links awakening, king of the ring, wiles fermat, les dawson dies, day of the tentacle |
| 1993-07 | Done | 8 | 3 | *Super Mario All-Stars* | jurassic park opens, pray number one, super mario all stars, maastricht confidence vote, christchurch by election |
| 1993-08 | Done | 6 | 3 | *Jurassic Park* | living on my own, jurassic park record, waiting lists, summerslam, new den |
| 1993-09 | Done | 9 | 3 | *Myst* | myst, ukip formed, sonic cd, mr vain, unemployment rises |
| 1993-10 | Done | 8 | 3 | *Frontier: Elite II* | back to basics, frontier elite ii, relight my fire, virtua fighter, jo grimond dies |
| 1993-11 | Done | 8 | 3 | *Disney's Aladdin* | england fail to qualify, bulger verdict, meat loaf number one, disneys aladdin, m40 minibus crash |
| 1993-12 | Done | 9 | 3 | *Doom* | doom, downing street declaration, diana withdraws, mr blobby christmas, starrcade |
| 1994-01 | Done | 9 | 3 | *Disney's Aladdin* | matt busby dies, royal rumble co winners, bae sells rover bmw, aladdin box office, torvill dean british title |
| 1994-02 | Done | 8 | 4 | *SimCity 2000* | mrs doubtfire record, cromwell street excavation, four more pits close, stephen milligan death, lillehammer winter olympics |
| 1994-03 | Done | 6 | 4 | *NBA Jam* | wrestlemania x, ira heathrow mortars, first women priests, philadelphia schindlers list, doop number one |
| 1994-04 | Done | 7 | 4 | *Doom* | grand national miinnehoma, rosemary west charged, take that everything changes, spring stampede, beethovens 2nd schindler |
| 1994-05 | Done | 9 | 4 | *Sonic the Hedgehog 3* | senna killed imola, channel tunnel opens, john smith dies, man utd double, four weddings number one |
| 1994-06 | Done | 8 | 4 | *World Cup USA '94* | chinook mull of kintyre, love is all around number one, dennis potter dies, european elections, world cup usa begins |
| 1994-07 | Done | 7 | 4 | *Star Wars: TIE Fighter* | hogan beats flair bash, blair labour leader, brazil win world cup, mi6 building opens, wet wet wet seven weeks |
| 1994-08 | Done | 8 | 4 | *Super Street Fighter II* | ira ceasefire, ecw breaks from nwa, norwich library fire, blair mori lead, the mask box office |
| 1994-09 | Done | 6 | 4 | *Mortal Kombat II* | roy castle dies, whigfield saturday night, fall brawl austin duggan, whitby goth weekend, clear and present danger |
| 1994-10 | Done | 7 | 4 | *Doom II: Hell on Earth* | cash for questions, lion king record, halloween havoc cage, speed box office, take that sure |
| 1994-11 | Done | 7 | 3 | *FIFA Soccer 95* | criminal justice act, schumacher hill adelaide, eurostar begins, first lottery draw, vicar of dibley frankenstein |
| 1994-12 | Done | 7 | 3 | *Donkey Kong Country* | savage wcw debut, sinn fein talks, east 17 stay another day, hindley whole life, dudley west by election |
| 1995-01 | Done | 6 | 3 | *Puzzle Bobble (Bust-a-Move)* | cantona assaults fan, fred west found dead, andy cole record fee, royal rumble 1995, cotton eye joe number one |
| 1995-02 | Done | 9 | 3 | *Star Wars: Dark Forces* | barings collapse, richey edwards disappears, fred perry dies, think twice number one, star trek generations |
| 1995-03 | Done | 6 | 3 | *Chrono Trigger* | cantona sentenced, queen northern ireland south africa, uncensored 1995, love can build a bridge, disclosure number one |
| 1995-04 | Done | 5 | 3 | *Mortal Kombat 3* | wrestlemania xi, back for good number one, phoneday, dumb and dumber, daewoo uk launch |
| 1995-05 | Done | 8 | 3 | *Light Crusader* | harold wilson dies, local elections 1995, oasis some might say, blackburn champions, robson jerome unchained melody |
| 1995-06 | Done | 7 | 3 | *Star Trek: The Next Generation – A Final Unity* | major resigns leader, bergkamp arsenal, common people u2, great american bash 1995, heatwave 1995 |
| 1995-07 | Done | 6 | 3 | *Castlevania: Dracula X* | major wins leadership, batman forever, collymore liverpool, boom boom boom, bash at the beach 1995 |
| 1995-08 | Done | 5 | 3 | *Tekken 2* | blur oasis country house, waterworld die hard, summerslam 1995, sunday pub hours, riverside stadium |
| 1995-09 | Done | 6 | 3 | *Wipeout* | bruno world champion, playstation europe, boombastic number one, fall brawl in your house 3, apollo 13 |
| 1995-10 | Done | 7 | 3 | *Command & Conquer* | morning glory released, douglas home dies, gangstas paradise, howarth defects, pocahontas |
| 1995-11 | Done | 8 | 3 | *Worms* | diana panorama, survivor series 1995, rose west guilty, goldeneye, robson jerome i believe |
| 1995-12 | Done | 8 | 4 | *Donkey Kong Country 2: Diddy's Kong Quest* | leeson jailed, earth song christmas, queen urges divorce, philip lawrence, rotblat nobel |
| 1996-01 | Done | 7 | 3 | *Duke Nukem 3D* | venables to quit england, scargill socialist labour, jesus to a child number one, maxwell brothers cleared, seven record opening |
| 1996-02 | Done | 7 | 4 | *Pocket Monsters Red and Green* | docklands bombing, jarvis cocker brits, diana agrees divorce, rail franchises begin, spaceman number one |
| 1996-03 | Done | 6 | 4 | *Civilization II* | dunblane massacre, bse cjd link, wrestlemania xii, how deep is your love, toy story record |
| 1996-04 | Done | 7 | 4 | *Resident Evil* | return of the mack, south east staffordshire, yorks divorce, new unitary authorities, john squire leaves roses |
| 1996-05 | Done | 6 | 4 | *UEFA Euro 96 England* | man united double, local elections hoddle, gina g number one, jon pertwee dies, slamboree 1996 |
| 1996-06 | Done | 7 | 4 | *Super Mario 64* | manchester bombing, euro 96 opens, england out on penalties, killing me softly, sex pistols reform |
| 1996-07 | Done | 7 | 4 | *Nights into Dreams* | dolly the sheep, bash at the beach 1996, shearer world record, forever love number one, olympic gold redgrave |
| 1996-08 | Done | 6 | 4 | *Quake* | oasis knebworth, wannabe number one, charles diana divorce, frank whittle dies, independence day record |
| 1996-09 | Done | 7 | 4 | *Crash Bandicoot* | oasis mtv awards, ready or not number one, fall brawl 1996, changing rooms begins, harding labour donation |
| 1996-10 | Pilot | 8 | 4 | *Tomb Raider* | Buried Alive, Two Fat Ladies, Cullen Report, Newcastle 5-0, Spice Girls |
| 1996-11 | Sample | 4 | 4 | *Command & Conquer: Red Alert* | Original C&VG November 1996 sample |
| 1996-12 | Done | 7 | 4 | *Command & Conquer: Red Alert* | gorst resigns whip, british nobel winners, dunblane number one, unemployment below two million, starrcade 1996 |
| 1997-01 | Done | 9 | 3 | *Diablo* | keegan quits newcastle, bullimore rescued, diana landmines, monarchy phone vote, chris evans quits radio 1 |
| 1997-02 | Done | 10 | 3 | *Mario Kart 64* | mail lawrence front page, dolly announced, stephen restorick, union jack dress, hindley whole life |
| 1997-03 | Done | 10 | 3 | *Turok: Dinosaur Hunter* | channel 5 launches, n64 uk launch, sun backs blair, wrestlemania 13, teletubbies begins |
| 1997-04 | Done | 9 | 3 | *Theme Hospital* | tiger woods masters, monday national, martin bell tatton, last british rail train, ecw barely legal |
| 1997-05 | Done | 9 | 3 | *Star Wars: X-Wing vs. TIE Fighter* | labour landslide, deep blue beats kasparov, cantona retires, katrina eurovision, bank of england independence |
| 1997-06 | Done | 9 | 3 | *Carmageddon* | harry potter published, tyson bites holyfield, hague tory leader, mmmbop number one, halifax floats |
| 1997-07 | Done | 8 | 3 | *Dungeon Keeper* | hong kong handover, ira ceasefire, pathfinder lands, versace murdered, canadian stampede |
| 1997-08 | Done | 7 | 3 | *V-Rally* | diana dies, men in black record, summerslam 1997, be here now, will smith number one |
| 1997-09 | Done | 8 | 3 | *Oddworld: Abe's Oddysee* | diana funeral, scotland votes yes, candle in the wind number one, mother teresa dies, full monty number one |
| 1997-10 | Done | 8 | 3 | *Lylat Wars (Star Fox 64)* | hell in a cell, thrustssc sound barrier, england qualify in rome, villeneuve champion, cassini launch |
| 1997-11 | Done | 9 | 3 | *GoldenEye 007* | montreal screwjob, bbc news online, luxor massacre, final fantasy vii uk, perfect day number one |
| 1997-12 | Done | 10 | 3 | *Grand Theft Auto* | landmine treaty, kyoto protocol, billy wright killed, starrcade 1997, teletubbies number one |
| 1998-01 | Done | 8 | 4 | *Resident Evil 2* | Lunar Prospector, Royal Rumble, Titanic UK, Oasis longest #1, Clinton denial |
| 1998-02 | Done | 7 | 3 | *Xenogears* | Nagano Olympics, Chumbawamba/Prescott, No Way Out, Celine Dion #1 |
| 1998-03 | Done | 6 | 4 | *StarCraft* | WrestleMania XIV, Titanic Oscars, Run-DMC vs Jason Nevins |
| 1998-04 | Done | 5 | 3 | *Unreal* | Good Friday Agreement, George Michael arrest, Pol Pot death, Inferno Match |
| 1998-05 | Done | 7 | 3 | *Gran Turismo* | Arsenal title, Sinatra death, Seinfeld finale, Over the Edge |
| 1998-06 | Done | 6 | 4 | *Banjo-Kazooie* | Beckham red card, Hell in a Cell (Mankind), Windows 98, B*Witched |
| 1998-07 | Done | 6 | 3 | *F-Zero X* | France World Cup, Saving Private Ryan, Festina scandal, Billie Piper record |
| 1998-08 | Done | 6 | 3 | *Tenchu: Stealth Assassins* | Omagh bombing, iMac G3, Clinton grand jury, Lock Stock, SummerSlam |
| 1998-09 | Done | 6 | 3 | *Metal Gear Solid* | Google incorporated, Millionaire debut, McGwire 62nd HR, Breakdown |
| 1998-10 | Done | 6 | 3 | *Fallout 2* | Pinochet arrest, Judgment Day, Game Boy Color, John Glenn, Cher Believe |
| 1998-11 | Done | 5 | 3 | *Half-Life* | Survivor Series Deadly Game, ISS Zarya launch |
| 1998-12 | Done | 6 | 3 | *The Legend of Zelda: Ocarina of Time* | Rock Bottom, Desert Fox, Clinton impeached, Spice Girls Goodbye #1 |

## 1992 sourcing note
From 1992 onward, games and cinema chart sections list only sourced No. 1s (games by format from the Wikipedia *1992 in video games* table, which cites CVG, Mean Machines and Amiga Power; cinema by week from *List of 1992 box office number-one films in the United Kingdom*). Music keeps the Official Charts top 5.

## 1993–1995 sourcing note
- 1993: *1993 in video games* has no UK monthly chart, so the games section shows the US Babbage's best-seller by format (labelled as such). December's news notes the UK top-selling game of the year.
- 1994: games section is the single HMV all-formats UK No. 1 per month (via CVG), plus UK arcade No. 1s (dedicated cabinet and PCB, via Edge/CVG) for February–October.
- 1995: games charts are the top 5 of CVG's "Chart Attack with HMV" all-formats chart, read from the retrocdn.net scans (April is the Gallup/ELSPA cartridge top 10, the only chart printed that issue). Month = the issue's cover month, following Wikipedia's 1994 table. May 1995 has none (scan blocked by a bot check) and December carries the uncited Wikipedia UK best-sellers of 1995 top 10s. August 1993 also has no spotlight.
- 1996 (Jan–Sep, Dec): only January has a games chart (CVG issue 170, p. 7, uncredited top 5); no chart pages were found in issues 171–181. May 1996 has no spotlight.

## 1997 sourcing note
- Games charts are the official ELSPA / Chart-Track "Leisure Software All Formats" top 5, read from dated screenshots of Teletext's *Digitiser* page (superpage58.com). The date in each section heading is the date of the archived page, so sales are from about a week earlier.
- 22 November 1997: Teletext printed *Final Fantasy VII* as PC. It is listed as PlayStation, the only version out at the time.
- Cinema: the weekend of 19–21 December 1997 is blank in the Wikipedia list; *Tomorrow Never Dies* (£3,248,776, second week) comes from https://www.25thframe.co.uk/box-office/box-office.php?chart=19971219&full=true (added in v3.4).

## v3.4 games chart update (21/12/2026; replaces the 1993, May 1995 and 1996 chart notes above)
- 1993: the US Babbage's lists were replaced by the UK all-formats console top 5 from Teletext's *Digitiser* (official ELSPA / Gallup chart). January and February are from one retailer, Virgin Games Centre.
- May 1995: top 5 of the CVG / HMV all-formats chart, issue 162 p. 113, read from the Internet Archive scan.
- 1996 February to December: official ELSPA CD and cartridge top 5s from *Digitiser* (Gallup in February, Chart-Track after). The CD chart covers consoles only until August and includes PC from September. No single all-formats chart was found. January keeps the CVG 170 chart.
- October and November 1996: these replaced the earlier pilot charts. October's listed *Resident Evil* on Saturn, a version not released until 1997, and November's had no source.
- May 1996 now has a spotlight, *UEFA Euro 96 England*. August 1993 still has none.
- The date in each section heading is the date of the archived Teletext page. Full source list, with fallbacks and rejected sources: games-chart-sources.md in the Claude project files.

## v3.5 cinema update (22/12/2026; replaces the cinema notes above)
- All 139 months now show the UK top 5 for the first weekend of the month, replacing the unlinked top 3s (69 months) and the Wikipedia weekly No. 1s (70 months).
- The figures come from a supplied file that credits 25thframe.co.uk. The 25thframe pages themselves were not opened for this update, so the entries are not verified line by line. 25thframe's terms forbid automated access; do not bulk-collect from it.
- The file's links pointed to the 1st of each month. They were rebuilt to the weekend's Friday, following the site's URL pattern, and not opened.
- Checks: dates, ranking order, week counts and running totals agree across months; 119 of 139 No. 1s match Wikipedia's weekly lists. The other 20 carry a note in their source line: 07/1987, 09/1987, 11/1987, 12/1987, 03/1988, 05/1989, 09/1989, 07/1990, 02/1992, 03/1994, 04/1994, 01/1995, 03/1995, 05/1995, 06/1995, 06/1996, 01/1997, 02/1997, 04/1997, 10/1998.
- Titles were tidied (missing apostrophes, capitals) and reissues marked. Figures before 1997 are approximate, according to the file.

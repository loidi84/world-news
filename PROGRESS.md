# World News Build Progress

## Status
- **Completed Eras:**
  - **1970:** all 12 months complete, added 24/12/2026
  - **1971:** all 12 months complete, added 24/12/2026
  - **1972:** all 12 months complete, added 24/12/2026
  - **1973:** all 12 months complete, added 24/12/2026
  - **1974:** all 12 months complete, added 24/12/2026
  - **1975:** all 12 months complete, added 24/12/2026
  - **1976:** all 12 months complete, added 24/12/2026
  - **1977:** all 12 months complete, added 24/12/2026
  - **1978:** all 12 months complete, added 24/12/2026
  - **1979:** all 12 months complete, added 24/12/2026
  - **1980:** all 12 months complete, added 24/12/2026
  - **1981:** all 12 months complete, added 24/12/2026
  - **1982:** all 12 months complete, added 24/12/2026
  - **1983:** all 12 months complete, added 24/12/2026
  - **1984:** all 12 months complete, added 24/12/2026
  - **1985:** all 12 months complete, added 24/12/2026
  - **1986:** all 12 months complete, added 24/12/2026
  - **1987:** January to December (all 12 months complete; January to May added 24/12/2026)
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
  - **1999:** January to December (all 12 months complete, added 22/12/2026)
  - **2000:** January to December (all 12 months complete, added 22/12/2026)
  - **2001:** January to December (all 12 months complete, added 24/12/2026)
  - **2002:** January to December (all 12 months complete, added 24/12/2026)
  - **2003:** all 12 months complete, added 24/12/2026
  - **2004:** all 12 months complete, added 24/12/2026
  - **2005:** all 12 months complete, added 24/12/2026
  - **2006:** all 12 months complete, added 24/12/2026
  - **2007:** all 12 months complete, added 24/12/2026
  - **2008:** all 12 months complete, added 24/12/2026
  - **2009:** all 12 months complete, added 24/12/2026
  - **2010:** all 12 months complete, added 24/12/2026
- **Total Archive Size:** 492 fully validated monthly datasets complete with **World News, Full Triple Charts (Music, Games & Cinema Box Office), and Gaming Spotlight** tabs.
- **Offline Bundle:** Root `bundle.js` compiled and up to date with all 492 months.
- **Validators:** `scripts/validate.ps1` passing with 0 errors and 0 warnings.
- **UI Features:**
  - Persistent Reading Position Memory & App Info: Automatically saves and restores your current Year, Month, Tab (`News`, `Gaming`, `Charts`, `★ Saved`), Page number, Wrestling filter state, and Scroll position in `localStorage` (`world_news_state`) so reopening the app resumes right where you left off. Settings now displays the live App Version, your current saved place, and a `Check for Updates & Reload` button.
  - Adjustable Story Text Size (Accessibility): Added dynamic text size scaling with 5 comfortable reading levels (85% Compact, 100% Default, 115% Large, 130% Larger, 150% Largest). Features a quick-cycle `aA` button on the top navigation bar, plus detailed stepper buttons (`A-` / `A+`), dropdown selector, and live preview in Settings (⚙), with persistent `localStorage` saving.
  - Responsive Single-Row Top Bar: Removed the redundant top "Page 2" button so the 4 tabs (`News`, `Gaming`, `Charts`, `★ Saved`) and tool icons (`🌙 / ☀️` Theme, `aA` Font Size, and `⚙` Settings) sit cleanly on a single row across all mobile screen sizes without wrapping onto an awkward extra line.
  - Interactive In-Article Page Pill: Replaced the static `PAGE 1 OF 2` badge in the newspaper header with an interactive button (`PAGE 1 OF 2 →` on page 1, `← PAGE 2 OF 2` on page 2) featuring tactile hover/active feedback and red arrow indicator, allowing 1-tap page turning right where the eye naturally lands.
  - Swipe Gestures to Turn Pages: Natural mobile touch swipe left/right to turn pages in News or flip forward/backward across months.
  - 100% Offline PWA (Service Worker): `sw.js` (v7) uses Network-First for HTML (so updates arrive immediately when online) and pre-caches the app shell, PNG/SVG icons, and root `bundle.js` for instant offline browsing on mobile devices.
  - Cinema Box Office Top 5: Charts tab features UK cinema box office across all months alongside singles and video game charts, complete with links to film articles and YouTube trailers.
  - Wrestling Story Tag & Chronicle Filter: Dedicated `🤼 Wrestling Only` toggle in the News header (or via the `WRESTLING` story tag). If a month has no wrestling event, it offers direct 1-tap navigation to the nearest previous and next historical pay-per-views.
  - Favorites / Scrapbook: Star button (`☆ Save`) on every news story and gaming spotlight to pin favorite moments to a dedicated `★ Saved` scrapbook stored in `localStorage`, complete with 1-click jump-back links.
  - Dark Mode: Quick toggle (`🌙 / ☀️`) in control bar, settings dropdown (System / Light / Dark), custom dark paper palette (`--paper: #222226`, `--paper-ink: #f0ede6`), dynamic mobile `<meta name="theme-color">` sync, and `localStorage` persistence.
  - Cleaned Settings: Removed obsolete "Edition" dropdown and dummy "Export EPUB" placeholder.
  - Editorial Topic Badges: Replaced generic "RESEARCHED" tag with actual newspaper section slugs (`POLITICS`, `FILM & TV`, `MUSIC`, `GAMES`, `WRESTLING`, etc.).
  - Topic Controls: Simple On / Off toggles in Settings for each topic with `localStorage` persistence.
  - Dynamic Date Dropdowns: Year dropdown dynamically populates from available data (`1987, 1988, 1989, 1990, 1991, 1992, 1993, 1994, 1995, 1996, 1997, 1998, 1999, 2000, 2001, 2002, 2003, 2004, 2005, 2006, 2007, 2008, 2009, 2010`). Selecting a year dynamically filters the Month dropdown to only populated months (e.g. 1987 shows June–December; 1988, 1989, 1990, 1991, and 1998 show all 12 months). Month-to-month arrow buttons (`←` / `→`) retain normal calendar stepping.
  - Link Deduplication: Automatically suppresses redundant "Source" links when the source is Wikipedia (linking directly to the Wikipedia article instead), while displaying "Source ↗" for external citations (e.g. BBC, Official Charts, archives).

## Completed Months (492 total)
| Month | Status | Stories | Charts | Spotlight Game | Notes |
|-------|--------|---------|--------|----------------|-------|
| 1970-01 | Done | 8 | 1 | *Buckaroo!* | age of majority, pertwee doctor who, question of sport, biafra surrenders, jumbo jet, bridge over troubled water |
| 1970-02 | Done | 9 | 1 | *Matchwitz* | bertrand russell, doomwatch, black sabbath, live at leeds, frazier ellis, womens liberation conference |
| 1970-03 | Done | 7 | 1 | *Masterpiece* | rhodesia republic, wandrin star, martin peters, cambodia coup, dana eurovision, up pompeii |
| 1970-04 | Done | 8 | 1 | *PanzerBlitz* | paul quits the beatles, elton john album, apollo 13, paisley bannside, morris minor to end, chelsea leeds replay |
| 1970-05 | Done | 10 | 1 | *Ploy* | kent state, let it be album, rindt monaco, back home, south africa tour cancelled, bobby moore bracelet |
| 1970-06 | Done | 9 | 1 | *Game of the Generals* | cleddau bridge collapse, em forster, in the summertime, england west germany, heath wins election, brazil italy final |
| 1970-07 | Done | 9 | 1 | *Which Witch?* | dan air comet, falls curfew, nicklaus sanders, dock strike emergency, edinburgh games, black tot day |
| 1970-08 | Done | 8 | 1 | *Jet Rocket* | the wonder of you, edward ii kiss, mangrove march, coronation street 1000, sdlp founded, isle of wight festival |
| 1970-09 | Done | 11 | 1 | *Renaissance of Infantry* | computer chess championship, jochen rindt, dawsons field, nijinsky triple crown, jimi hendrix, first glastonbury |
| 1970-10 | Done | 11 | 1 | *Conway's Game of Life* | janis joplin, october crisis, bp forties oil, bobo brazil atlanta, play for today, ali quarry |
| 1970-11 | Done | 13 | 1 | *Kriegspiel* | the goodies, de gaulle, bhola cyclone, lunokhod 1, miss world protest, ten shilling note |
| 1970-12 | Done | 11 | 1 | *SHRDLU* | willy brandt kneels, polish protests, venera 7, the railway children, elvis meets nixon, i hear you knocking |
| 1971-01 | Done | 10 | 1 | *Uno* | funk brisco st louis, ibrox disaster, open university broadcasts, jackson kidnapped, koloff beats sammartino, amin coup |
| 1971-02 | Done | 8 | 1 | *Landslide* | rolls royce bankrupt, apollo 14, swiss women vote, morales champion, decimal day, mr benn |
| 1971-03 | Done | 9 | 1 | *Chainmail* | stones goodbye tour, stairway ulster hall, ali frazier, harold lloyd, get carter, east pakistan |
| 1971-04 | Done | 7 | 1 | *Baseball* | eurovision dublin, stravinsky, two ronnies, salyut 1, sticky fingers, morris marina |
| 1971-05 | Done | 10 | 1 | *Speed Circuit* | double barrel, arsenal double, jagger wedding, chelsea cup winners cup, stewart monaco, mariner 9 |
| 1971-06 | Done | 9 | 1 | *Tractics* | wwwf tag title, hard rock cafe, milk snatcher, ucs liquidation, parkinson begins, soyuz 11 |
| 1971-07 | Done | 12 | 1 | *Stay Alive* | jim morrison, goolagong wimbledon, louis armstrong, get it on, ucs work in, apollo 15 |
| 1971-08 | Done | 11 | 1 | *Origins of World War II* | concert for bangladesh, chay blyth, internment, whos next, harvey smith v sign, nixon shock |
| 1971-09 | Done | 9 | 1 | *Star Trek* | imagine, khrushchev, attica, greenpeace, the persuaders, operation foot |
| 1971-10 | Done | 11 | 1 | *Computer Space* | ct scan, walt disney world, generation game, maggie may, commons votes for europe, prospero |
| 1971-11 | Done | 9 | 1 | *Galaxy Game* | led zeppelin iv, duel, coz i luv you, intel 4004, cairngorm disaster, db cooper |
| 1971-12 | Done | 10 | 1 | *The Oregon Trail* | mcgurks bar, montreux fire, mangrove nine, juliane koepcke, morecambe and wise previn, diamonds are forever |
| 1972-01 | Done | 10 | 1 | *Mastermind* | rose heilbron old bailey, miners strike begins, queen elizabeth burns, clockwork orange uk, new japan founded, bloody sunday |
| 1972-02 | Done | 11 | 1 | *Fireball* | dublin embassy burned, hereford beat newcastle, wings nottingham, ziggy at the toby jug, saltley gate, nixon in china |
| 1972-03 | Done | 9 | 1 | *Killer Shark* | pioneer 10, stoke league cup, nilsson without you, the godfather, direct rule, tutankhamun exhibition |
| 1972-04 | Done | 9 | 1 | *Empire* | newsround, ford granada, sorry i havent a clue, amazing grace pipes, apollo 16, rowing the pacific |
| 1972-05 | Done | 11 | 1 | *Table Tennis* | leeds win fa cup, derby champions, spurs first uefa cup, qe2 bomb threat, spaghetti junction, duke of windsor |
| 1972-06 | Done | 10 | 1 | *4000 A.D.* | napalm photograph, eltham rail crash, ziggy stardust album, watergate break in, staines air disaster, atari founded |
| 1972-07 | Done | 8 | 1 | *Outdoor Survival* | first gay pride march, women at the garden, donny osmond puppy love, wimbledon sunday, trevino muirfield, bloody friday |
| 1972-08 | Done | 6 | 1 | *Chess 3.0* | ugandan asians expelled, superstar west end, schools out, dino bravo grand prix, prince william gloucester, olga korbut |
| 1972-09 | Done | 14 | 1 | *Magnavox Odyssey* | fischer beats spassky, mary peters gold, spitz seven golds, munich massacre, mastermind begins, showdown at shea |
| 1972-10 | Done | 10 | 1 | *Spacewar!* | pebble mill at one, betjeman laureate, andes crash, mouldy old dough, emmerdale farm, gordon banks crash |
| 1972-11 | Done | 8 | 1 | *Pong* | ezra pound, wage freeze, nixon landslide, clair, first england womens match, my ding a ling |
| 1972-12 | Done | 12 | 1 | *Blackmoor* | angry brigade verdict, apollo 17, jean mcconville, ric flair debut, poseidon adventure, managua earthquake |
| 1973-01 | Done | 12 | 1 | *Lemonade Stand* | uk joins eec, last of the summer wine pilot, aloha from hawaii, foreman beats frazier, roe v wade, paris peace accords |
| 1973-02 | Done | 6 | 1 | *Moonlander* | the wombles, some mothers do ave em, thalidomide court of appeal, valentine in japan, block buster union, wounded knee |
| 1973-03 | Done | 14 | 1 | *Paddle Battle* | dark side of the moon, cum on feel the noize, old bailey bomb, border poll, are you being served, red rum first national |
| 1973-04 | Done | 10 | 1 | *Hunt the Wumpus* | vat, first mobile call, world trade center, pablo picasso, invicta crash, tie a yellow ribbon |
| 1973-05 | Done | 10 | 1 | *Empire* | sunderland fa cup, the ascent of man, skylab, lambton jellicoe, race beats funk, tubular bells |
| 1973-06 | Done | 7 | 1 | *Trek73* | concordski crash, dory funk sr dies, tt boycott, secretariat belmont, can the can, rubber bullets |
| 1973-07 | Done | 10 | 1 | *Space Race* | ziggy retires, live and let die, wimbledon boycott, bruce lee, brisco beats race, markham colliery |
| 1973-08 | Done | 8 | 1 | *101 BASIC Computer Games* | summerland, james beck, hip hop party, american graffiti, bloody sunday inquest, stockholm syndrome |
| 1973-09 | Done | 7 | 1 | *Pong Doubles* | jrr tolkien, puerto rico capitol, chile coup, big biba, battle of the sexes, wh auden |
| 1973-10 | Done | 14 | 1 | *Gotcha* | goodbye yellow brick road, yom kippur war, dont look now wicker man, england poland, sydney opera house, saturday night massacre |
| 1973-11 | Done | 7 | 1 | *Elimination!* | cod war ends, miners overtime ban, princess anne wedding, snuka beats ramos, skylab 4, athens polytechnic |
| 1973-12 | Done | 9 | 2 | *Maze* | stasiak beats morales, pioneer 10 jupiter, sunningdale, british nobel prizes, sammartino regains title, merry xmas everybody |
| 1974-01 | Done | 7 | 2 | *Dungeons & Dragons* | three day week, it aint half hot mum, tiswas, valiants first title, the sting, tiger feet |
| 1974-02 | Done | 9 | 2 | *Rebound* | ronnie biggs found, m62 coach bomb, patty hearst, bagpuss, solzhenitsyn expelled, february election |
| 1974-03 | Done | 9 | 2 | *Spasim* | turkish airlines 981, hiroo onoda, the exorcist, princess anne kidnap, terracotta army, british airways |
| 1974-04 | Done | 10 | 2 | *TV Basketball* | new counties, carrie novel, abba eurovision, hank aaron 715, carnation revolution, denis law backheel |
| 1974-05 | Done | 12 | 2 | *Gran Trak 10* | ramsey sacked, willy brandt resigns, dublin monaghan bombs, smiling buddha, duke ellington dies, ulster workers strike |
| 1974-06 | Done | 9 | 2 | *Star Trader* | flixborough, pertwee leaves, world cup opens, red lion square, parliament bomb, first barcode |
| 1974-07 | Done | 10 | 2 | *Airfight* | world cup final, shankly retires, tower bomb, cyprus invasion, lawler king, mama cass |
| 1974-08 | Done | 9 | 2 | *Wander* | philippe petit, nixon resigns, court line, three degrees, kojak, lindbergh |
| 1974-09 | Done | 9 | 2 | *Touch Me* | rising damp, porridge, evel knievel canyon, clough sacked, kung fu fighting, ceefax |
| 1974-10 | Done | 7 | 2 | *Qwak!* | guildford bombs, october election, billy robinson film, roobarb, everything i own, rumble in the jungle |
| 1974-11 | Done | 9 | 2 | *Tank* | lord lucan, mcdonalds woolwich, arecibo message, birmingham bombs, lucy, nick drake |
| 1974-12 | Done | 8 | 2 | *Speed Race* | baba brisco, last monty python, golden gun, lonely this christmas, john stonehouse, cyclone tracy |
| 1975-01 | Done | 10 | 2 | *Anti-Aircraft* | altair 8800, the sweeney, clough forest, lesley whittle, channel tunnel cancelled, blood on the tracks |
| 1975-02 | Done | 9 | 2 | *Pedit5* | pilot january, thatcher leader, pg wodehouse, towering inferno, make me smile, moorgate |
| 1975-03 | Done | 9 | 2 | *Indy 800* | chaplin knighted, genesis daleks, onassis, bye bye baby, king faisal, tommy |
| 1975-04 | Done | 11 | 2 | *Steeplechase* | holy grail, the good life, micro soft, josephine baker, phnom penh, fall of saigon |
| 1975-05 | Done | 10 | 2 | *Crash 'N Score* | vauxhall chevette, west ham fulham, betamax, junko tabei, barbara hepworth, bayern leeds |
| 1975-06 | Done | 9 | 2 | *Panther* | snow in june, eec referendum, lucan inquest, jaws, cricket world cup, im not in love |
| 1975-07 | Done | 9 | 2 | *Dungeon* | valentine us title, ashe wimbledon, this is ceefax, apollo soyuz, jimmy hoffa, miami showband |
| 1975-08 | Done | 13 | 2 | *Shark Jaws* | inflation white paper, shostakovich, leyland nationalised, rocky horror, birmingham six, headingley george davis |
| 1975-09 | Done | 9 | 2 | *Moria* | hilton bomb, sailing, wish you were here, fawlty towers, flair mcdaniel hair, haston scott everest |
| 1975-10 | Done | 10 | 2 | *Gun Fight* | thrilla in manila, flair plane crash, lennon sean, saturday night live, guildford four, bohemian rhapsody |
| 1975-11 | Done | 11 | 2 | *Home Pong* | forties oil, sex pistols first gig, bockwinkel champion, whitlam dismissed, franco, graham hill |
| 1975-12 | Done | 10 | 2 | *Jet Fighter* | balcombe street, funk beats brisco, black panther caught, rumpole, naked civil servant, equal pay |
| 1976-01 | Done | 10 | 2 | *Stunt Cycle* | january gale, kingsmill, paddington on bbc1, agatha christie, concorde enters service, mamma mia number one |
| 1976-02 | Done | 10 | 2 | *LeMans* | franz klammer, lockheed bribes, taxi driver, john curry gold, iceland breaks relations, ls lowry |
| 1976-03 | Done | 10 | 2 | *Outlaw* | harold wilson resigns, patty hearst convicted, argentine coup, field marshal montgomery, body shop opens, save your kisses |
| 1976-04 | Done | 9 | 2 | *Death Race* | apple founded, eurovision hague, callaghan pm, howard hughes, ramones album, starsky hutch |
| 1976-05 | Done | 9 | 2 | *Breakout* | southampton cup, fernando, thorpe resigns, presidents men, ali dunn, lavender list |
| 1976-06 | Done | 9 | 2 | *Sea Wolf* | pistols manchester, the omen, soweto, panenka, ali inoki, heatwave |
| 1976-07 | Done | 13 | 2 | *Quiz Show* | entebbe, clash first, seveso, comaneci ten, viking 1, tangshan |
| 1976-08 | Done | 9 | 2 | *F-1* | lauda crash, rock against racism, stonehouse jailed, peace women, viv richards oval, minister for drought |
| 1976-09 | Done | 10 | 2 | *The Amazing Maze Game* | muppet show, reginald perrin, mao, dancing queen, enterprise, four candles |
| 1976-10 | Done | 9 | 2 | *Heavyweight Champ* | swap shop, intercity 125, gang of four, new rose, sarah jane, hunt champion |
| 1976-11 | Done | 7 | 2 | *Blockade* | carter elected, cradock troake, marty jones, rocky, last waltz, anarchy uk |
| 1976-12 | Done | 10 | 2 | *Fonz* | bill grundy, marley shot, flying pig, benjamin britten, hotel california, imf loan |
| 1977-01 | Done | 11 | 2 | *Night Driver* | charlies angels, emi drops the pistols, sinclair pocket tv, anthony eden, peter finch, rocky |
| 1977-02 | Done | 8 | 2 | *Sprint 2* | rumours, harley race champion, morph, when i need you, julie covington, 2000 ad |
| 1977-03 | Done | 8 | 2 | *Boot Hill* | tom pryce, chanson damour, centenary test, lib lab pact, knowing me knowing you, tenerife |
| 1977-04 | Done | 11 | 2 | *Triple Hunt* | red rum third, jesus of nazareth, the clash album, snooker at the crucible, annie hall, superstar graham champion |
| 1977-05 | Done | 10 | 2 | *Canyon Bomber* | hms invincible launched, eurovision wembley, joan crawford, liverpool european cup, star wars opens, god save the queen |
| 1977-06 | Done | 8 | 2 | *Super Bug* | scotland at wembley, silver jubilee, apple ii on sale, supremes farewell, alternative 3, grunwick pickets |
| 1977-07 | Done | 9 | 2 | *Circus* | virginia wade wimbledon, spy who loved me, duel in the sun, revie quits england, new york blackout, i feel love |
| 1977-08 | Done | 10 | 2 | *Empire* | dalglish to liverpool, boycott hundredth, battle of lewisham, wow signal, elvis presley, voyager 2 launched |
| 1977-09 | Done | 8 | 2 | *Combat* | krypton factor, steve biko, marc bolan, maria callas, man utd expelled, skytrain |
| 1977-10 | Done | 10 | 2 | *Air-Sea Battle* | we are the champions, bing crosby, mogadishu rescue, lynyrd skynyrd crash, last smallpox case, never mind the bollocks |
| 1977-11 | Done | 10 | 2 | *Surround* | abigails party, dads army ends, firefighters strike, close encounters, sadat in israel, concorde to new york |
| 1977-12 | Done | 10 | 2 | *Mattel Auto Race* | inoki great antonio, saturday night fever, mull of kintyre, morecambe and wise 28m, charlie chaplin, star wars in britain |
| 1978-01 | Done | 12 | 2 | *Basketball* | blakes 7, all creatures great and small, piers in the storm, sex pistols split, mull of kintyre, cosmos 954 |
| 1978-02 | Done | 11 | 2 | *Space Wars* | uptown top ranking, grange hill, first embassy darts, spinks beats ali, la mon, take a chance on me |
| 1978-03 | Done | 12 | 2 | *Sargon* | chaplin stolen, pennies from heaven, hitchhikers guide, wuthering heights, aldo moro, close encounters |
| 1978-04 | Done | 13 | 2 | *Fire Truck* | rumpole of the bailey, matchstalk men, forest champions, eurovision nul points, reardon wins sixth, rock against racism |
| 1978-05 | Done | 9 | 2 | *Simon* | first spam, altab ali, ipswich win cup, everest without oxygen, liverpool keep european cup, rivers of babylon |
| 1978-06 | Done | 10 | 2 | *Beneath Apple Manor* | naomi james, archie gemmill, ceausescu at the palace, youre the one that i want, evita, argentina win world cup |
| 1978-07 | Done | 12 | 2 | *Space Invaders* | kenny everett video show, taunton sleeper fire, navratilova wins wimbledon, borg three in a row, picnic at blackbushe, louise brown |
| 1978-08 | Done | 11 | 2 | *Adventureland* | edmonton games, pope paul vi, chrysler sells up, double eagle ii, midnight express, three times a lady |
| 1978-09 | Done | 14 | 2 | *Super Breakout* | no election, georgi markov, keith moon, grease, ali regains title, camp david |
| 1978-10 | Done | 9 | 2 | *Football* | nancy spungen, john paul ii, connections, morecambe and wise move, watership down, summer nights |
| 1978-11 | Done | 14 | 2 | *Slot Racers* | edward and mrs simpson, butterflies, jonestown, rat trap, harvey milk, viv anderson |
| 1978-12 | Done | 10 | 2 | *Star Fire* | golda meir, lufthansa heist, superman, bbc goes dark, marys boy child, the sweeney ends |
| 1979-01 | Done | 10 | 2 | *Pirate Adventure* | ymca, phnom penh, crisis what crisis, the shah goes, life on earth, superman at number one |
| 1979-02 | Done | 8 | 2 | *The Count* | khomeini comes back, sid vicious, heart of glass, the first million pound footballer, halloween, worzel gummidge |
| 1979-03 | Done | 12 | 2 | *Space Invaders Part II* | voyager at jupiter, i will survive, richard beckinsale, egypt and israel, one vote, three mile island |
| 1979-04 | Done | 7 | 2 | *Head On* | the last rt, idi amin goes, bright eyes, battlestar galactica, blair peach, terry griffiths |
| 1979-05 | Done | 8 | 2 | *Microsoft Adventure* | mrs thatcher wins, the five minute final, the warriors, elton in russia, flight 191, forest win in munich |
| 1979-06 | Done | 9 | 2 | *Superman* | the 200th derby, paul daniels, john wayne, the muppet movie, jeremy thorpe, are friends electric |
| 1979-07 | Done | 11 | 2 | *Lunar Lander* | walkman, skylab falls, disco demolition night, coe mile, seve, i dont like mondays |
| 1979-08 | Done | 10 | 2 | *Temple of Apshai* | itv strike, fastnet, john stonehouse, moonraker, porridge film, mountbatten |
| 1979-09 | Done | 13 | 2 | *Galaxian* | pioneer 11, tinker tailor, balloon escape, alien, cars, message in a bottle |
| 1979-10 | Done | 14 | 2 | *Warrior* | the pope in ireland, hounsfield, hitchhikers guide, video killed the radio star, fawlty towers, minder |
| 1979-11 | Done | 11 | 2 | *Monaco GP* | iran hostages, to the manor born, anthony blunt, life of brian, monkey, erebus |
| 1979-12 | Done | 12 | 2 | *Lunar Rescue* | the who cincinnati, mother teresa, london calling, another brick in the wall, right to buy, afghanistan |
| 1980-01 | Done | 11 | 2 | *Computer Bismarck* | hi de hi, steel strike, paul mccartney in prison, brass in pocket, zbyszko turns on bruno, the zx80 |
| 1980-02 | Done | 8 | 2 | *Rogue* | the specials ep, coward of the county, bon scott, robin cousins, miracle on ice, yes minister |
| 1980-03 | Done | 10 | 2 | *Space Invaders* | dixie dean, radio caroline sinks, kramer vs kramer, going underground, archbishop romero, kielland oil rig |
| 1980-04 | Done | 10 | 2 | *Ball* | st pauls riot, goodbye ena sharples, alton towers, zimbabwe, eagle claw, alfred hitchcock |
| 1980-05 | Done | 9 | 2 | *Pac-Man* | iranian embassy, west ham cup, ian curtis, mount st helens, empire strikes back, who shot jr |
| 1980-06 | Done | 8 | 2 | *Adventure* | cnn starts, goodbye magpie, euro 80, friday the 13th, cruise missiles, crying |
| 1980-07 | Done | 8 | 2 | *Olympic Decathlon* | goolagong wins, borg mcenroe, peter sellers, allan wells, ovett and coe, goodhew and thompson |
| 1980-08 | Done | 10 | 2 | *Moon Cresta* | bologna station, airplane, showdown at shea, the winner takes it all, the gdansk shipyard, ashes to ashes |
| 1980-09 | Done | 9 | 2 | *King & Balloon* | hercules the bear, kate bush number one, iran and iraq, john bonham, hagler beats minter, dont stand so close |
| 1980-10 | Done | 11 | 2 | *Crazy Climber* | holmes beats ali, the shining, the austin metro, the ladys not for turning, the elephant man, woman in love |
| 1980-11 | Done | 13 | 2 | *Berzerk* | reagan wins, steve mcqueen, voyager at saturn, who shot jr, no mas, super trouper |
| 1980-12 | Done | 10 | 2 | *Zork I* | john lennon, morales beats patera, flash gordon, starting over, rendlesham forest, no one quite like grandma |
| 1981-01 | Done | 10 | 2 | *Asteroids* | yorkshire ripper charged, hitchhikers guide on tv, lennon imagine, new cross fire, reagan and the hostages, gang of four |
| 1981-02 | Done | 9 | 2 | *Defender* | linwood to close, murdoch buys the times, phil collins face value, stardust fire, shaddap you face, charles and diana engaged |
| 1981-03 | Done | 12 | 2 | *Scramble* | sinclair zx81, tom baker leaves doctor who, mike hailwood, first london marathon, reagan shot, chariots of fire |
| 1981-04 | Done | 11 | 2 | *Missile Command* | bucks fizz win eurovision, aldaniti and bob champion, bobby sands elected, brixton riot, first space shuttle, steve davis world champion |
| 1981-05 | Done | 12 | 2 | *Warlords* | andre breaks his ankle, bobby sands dies, adam ant stand and deliver, bob marley, pope shot, ricky villa cup final |
| 1981-06 | Done | 11 | 2 | *Ultima* | shergar derby, five young men, israel bombs iraqi reactor, shots at the queen, smokey robinson, for your eyes only |
| 1981-07 | Done | 12 | 2 | *Donkey Kong* | mcenroe beats borg, toxteth riots, ghost town, bothams test match, royal wedding, raiders of the lost ark |
| 1981-08 | Done | 12 | 2 | *Frogger* | mtv starts, green door, air traffic controllers sacked, ibm personal computer, voyager 2 at saturn, coe and ovett |
| 1981-09 | Done | 12 | 2 | *Galaga* | greenham common, tainted love, only fools and horses, gold from the edinburgh, postman pat, bill shankly |
| 1981-10 | Done | 15 | 2 | *Tempest* | bryan robson record, hunger strike ends, big daddy giant haystacks, anwar sadat killed, chelsea barracks bomb, brideshead revisited |
| 1981-11 | Done | 13 | 2 | *Qix* | columbia goes again, american werewolf, england beat hungary, under pressure, a hundred tornadoes, shirley williams wins crosby |
| 1981-12 | Done | 12 | 2 | *3D Monster Maze* | the bbc micro, scargill leads the miners, ali last fight, dont you want me, martial law in poland, penlee lifeboat |
| 1982-01 | Done | 11 | 2 | *Ms. Pac-Man* | peter davison doctor who, commodore 64, coldest day, steve davis 147, mark thatcher found, three million unemployed |
| 1982-02 | Done | 11 | 2 | *Zaxxon* | laker airways collapses, next opens, town called malice, thelonious monk, delorean receivership, bbc computer programme |
| 1982-03 | Done | 11 | 2 | *Pac-Man* | venera 13 on venus, barbican centre opens, john belushi, harry h corbett, jenkins wins hillhead, chariots of fire oscars |
| 1982-04 | Done | 10 | 2 | *Dig Dug* | argentina invades falklands, tiswas ends, lawler piledrives kaufman, arthur lowe, zx spectrum, eurovision harrogate |
| 1982-05 | Done | 12 | 2 | *Robotron: 2084* | belgrano sunk, gilles villeneuve, higgins wins snooker, villa win european cup, goose green, pope in britain |
| 1982-06 | Done | 12 | 2 | *Football Manager* | israel invades lebanon, falklands surrender, robson goal 27 seconds, roberto calvi, prince william born, flight nine loses all engines |
| 1982-07 | Done | 11 | 2 | *Moon Patrol* | happy talk, prudom manhunt ends, man in queens bedroom, italy win world cup, hyde park bombs, last ford cortina |
| 1982-08 | Done | 9 | 2 | *Donkey Kong Jr.* | britoil, prince william christened, tiger mask dynamite kid, come on eileen, henry fonda, ingrid bergman |
| 1982-09 | Done | 10 | 2 | *Joust* | eye of the tiger, douglas bader, veneno beats flair, blade runner, princess grace, sabra and shatila |
| 1982-10 | Done | 12 | 2 | *Q*bert* | compact disc, pass the dutchie, boys from the blackstuff, mary rose raised, ford sierra, culture club number one |
| 1982-11 | Done | 12 | 2 | *Time Pilot* | channel 4 begins, the tube begins, young ones begin, death of brezhnev, vietnam memorial, thriller |
| 1982-12 | Done | 12 | 2 | *E.T. the Extra-Terrestrial* | artificial heart, only fools chandelier, gandhi, droppin well bomb, et in britain, the snowman |
| 1983-01 | Done | 9 | 2 | *The Hobbit* | stephen waldorf shot, breakfast time launch, borg retires, iras launched, billy fury dies, seat belts compulsory |
| 1983-02 | Done | 10 | 2 | *Xevious* | tv am launches, karen carpenter dies, shergar stolen, dennis nilsen arrested, knight rider uk, mash ends |
| 1983-03 | Done | 10 | 2 | *Gyruss* | billie jean number one, compact disc uk, reagan star wars, motown 25 moonwalk, liverpool league cup, anthony blunt dies |
| 1983-04 | Done | 10 | 2 | *Pole Position* | roland rat arrives, corbiere grand national, lets dance number one, gandhi oscars, pound coin, hitler diaries |
| 1983-05 | Done | 10 | 2 | *Jetpac* | true number one, thatcher calls election, aberdeen beat real madrid, dundee united champions, return of the jedi, fa cup final replay |
| 1983-06 | Done | 11 | 2 | *Dragon's Lair* | piggott ninth derby, every breath you take, thatcher landslide, the black adder, sally ride in space, india win world cup |
| 1983-07 | Done | 12 | 2 | *Mario Bros.* | mcenroe wins wimbledon, samantha smith moscow, commons rejects hanging, nintendo famicom, the a team begins, david niven |
| 1983-08 | Done | 10 | 2 | *Manic Miner* | nationwide ends, belfast supergrass trial, tiger mask retires, first world athletics, ninoy aquino shot, blockbusters begins |
| 1983-09 | Done | 12 | 2 | *Star Wars* | korean airliner shot down, motorola mobile phone, karma chameleon, maze prison escape, petrov false alarm, australia wins americas cup |
| 1983-10 | Done | 11 | 3 | *Track & Field* | kinnock labour leader, thrust2 land speed record, superted and bananaman, snuka leaps from cage, beirut barracks bombing, grenada invasion |
| 1983-11 | Done | 13 | 3 | *Ant Attack* | dennis nilsen sentenced, uptown girl, auf wiedersehen pet, cruise missiles greenham, starrcade 83, brinks mat robbery |
| 1983-12 | Done | 11 | 3 | *Chuckie Egg* | cabbage patch kids, thriller video, heart lung transplant, the day after, harrods bomb, iron sheik beats backlund |
| 1984-01 | Done | 11 | 3 | *Atic Atac* | elsie tanner leaves, jewel in the crown, sarah tisdall charged, relax bbc ban, hulk hogan iron sheik, apple macintosh |
| 1984-02 | Done | 10 | 3 | *Punch-Out!!* | nissan britain deal, el santo dies, first untethered spacewalk, yuri andropov dies, torvill dean bolero, spitting image begins |
| 1984-03 | Done | 11 | 3 | *Jet Set Willy* | benn wins chesterfield, miners strike begins, arnold ridley dies, gerry adams shot, colin baker doctor who, boat race barge |
| 1984-04 | Done | 10 | 3 | *Duck Hunt* | marvin gaye killed, bomber harris dies, terms of endearment oscars, solar max repair, tommy cooper dies, yvonne fletcher |
| 1984-05 | Done | 11 | 3 | *King's Quest* | liverpool garden festival, diana dors dies, kerry von erich title, thames barrier opened, eric morecambe dies, liverpool european cup rome |
| 1984-06 | Done | 11 | 3 | *Sabre Wulf* | senna monaco rain, golden temple amritsar, crimewatch begins, two tribes number one, barnes brazil goal, battle of orgreave |
| 1984-07 | Done | 11 | 3 | *The Lords of Midnight* | dikko affair, mcenroe wimbledon 1984, york minster fire, maxwell buys mirror, llyn earthquake, los angeles olympics open |
| 1984-08 | Done | 10 | 3 | *Wanted: Monty Mole* | richard burton dies, tessa sanderson javelin, daley thompson decathlon, decker budd collision, coe 1500 gold, west indies blackwash |
| 1984-09 | Done | 10 | 3 | *Elite* | bbc six oclock news, dna fingerprinting, madonna mtv awards, prince harry born, threads bbc2, hong kong agreement |
| 1984-10 | Done | 12 | 3 | *Daley Thompson's Decathlon* | leonard rossiter dies, thomas the tank engine, brighton bomb, john lowe nine darter, ethiopia famine report, indira gandhi assassinated |
| 1984-11 | Done | 10 | 3 | *Knight Lore* | reagan landslide, nightmare on elm street, bt share sale, oxford circus fire, band aid recording, david wilkie killed |
| 1984-12 | Done | 12 | 3 | *Ghostbusters* | bhopal gas leak, eccles rail crash, beverly hills cop, bucks fizz crash, band aid number one, gorbachev visits thatcher |
| 1985-01 | Done | 12 | 3 | *Skool Daze* | first mobile call, sinclair c5, victoria wood seen on tv, red phone boxes, wilfrid brambell, i want to know what love is |
| 1985-02 | Done | 8 | 3 | *Alien 8* | gibraltar gate opens, i know him so well, clive ponting acquitted, wogan three nights, war to settle the score, eastenders begins |
| 1985-03 | Done | 11 | 3 | *Everyone’s a Wally* | miners strike ends, gorbachev chosen, al fayed harrods, you spin me round, dr beeching, first wrestlemania |
| 1985-04 | Done | 11 | 3 | *Dynamite Dan* | max headroom, wham in china, hagler hearns, we are the world, new coke, dennis taylor black ball |
| 1985-05 | Done | 10 | 3 | *Gradius* | nineteen, bradford fire, first saturday nights main event, ozone hole, brothers in arms, heysel |
| 1985-06 | Done | 8 | 3 | *The Way of the Exploding Fist* | battle of the beanfield, mengele grave, mcguigan pedroza, a view to a kill, the crowd, brighton bomb charge |
| 1985-07 | Done | 10 | 3 | *Hang-On* | ruth lawrence, boris becker, rainbow warrior, live aid, amiga launch, steve cram mile |
| 1985-08 | Done | 10 | 3 | *Fairlight* | into the groove, running up that hill, white house farm, japan air lines 123, heart lung harefield, manchester air disaster |
| 1985-09 | Done | 10 | 3 | *Super Mario Bros.* | titanic found, ashes 1985, handsworth, jock stein, ryder cup belfry, mexico city earthquake |
| 1985-10 | Done | 13 | 3 | *Monty on the Run* | kinnock militant, rock hudson, mansell prost brands hatch, achille lauro, les miserables, orson welles yul brynner |
| 1985-11 | Done | 14 | 3 | *Paradroid* | edge of darkness, kasparov champion, diana travolta, armero, anglo irish agreement, geneva summit |
| 1985-12 | Done | 11 | 3 | *Commando* | philip larkin, back to the future, saving all my love, comic relief begins, merry christmas everyone, dian fossey |
| 1986-01 | Done | 12 | 3 | *Uridium* | phil lynott, heseltine walks out, blackadder ii, catchphrase, channel tunnel announced, challenger |
| 1986-02 | Done | 10 | 3 | *Turbo Esprit* | baby doc flees, savage intercontinental title, halleys comet, sharansky freed, billy ocean tough, marcos flees |
| 1986-03 | Done | 12 | 3 | *Spindizzy* | bundy attacks hogan, freddie starr hamster, giotto, cliff richard young ones, james cagney, glc abolished |
| 1986-04 | Done | 13 | 3 | *Bomb Jack* | comic relief live, west tip grand national, amstrad buys sinclair, wrestlemania 2, oxford united league cup, chernobyl |
| 1986-05 | Done | 11 | 3 | *Batman* | bread, joe johnson snooker, steaua european cup, liverpool double, the chicken song, moonlighting |
| 1986-06 | Done | 10 | 3 | *Thrust* | anna neagle, derek hatton expelled, benny goodman, hand of god, wham the final, world cup 1986 final |
| 1986-07 | Done | 9 | 3 | *Ghosts ’n Goblins* | lineker rush transfers, becker wimbledon 1986, queen wembley, andrew and sarah wedding, dusty rhodes bash, lemond tour de france |
| 1986-08 | Done | 11 | 3 | *Metroid* | the golden girls, colin eastenders, lady in red, botham returns, the big event toronto, henry moore |
| 1986-09 | Done | 10 | 3 | *Castlevania* | gcse begins, casualty, nissan sunderland, pat phoenix, communards number one, honeyghan beats curry |
| 1986-10 | Done | 13 | 3 | *The Sentinel* | the independent, phantom of the opera, reykjavik summit, queen in china, mansell adelaide tyre, big bang |
| 1986-11 | Done | 8 | 2 | *Alex Kidd in Miracle World* | ferguson manchester united, take my breath away, singing detective, aids campaign, tyson youngest champion, cary grant dies |
| 1986-12 | Done | 13 | 3 | *Gauntlet* | british gas sid, crocodile dundee, hogan orndorff cage, housemartins caravan, papworth triple transplant, den and angie christmas |
| 1987-01 | Done | 11 | 3 | *Zelda II: The Adventure of Link* | inspector morse, filthy rich and catflap, the last resort, big freeze 1987, jack your body, hart foundation win tag titles |
| 1987-02 | Done | 13 | 3 | *Contra* | liberace, princess anne question of sport, cynthia payne acquitted, andy warhol, stand by me levis, supernova 1987a |
| 1987-03 | Done | 10 | 3 | *Feud* | tutti frutti, danny kaye, the joshua tree, french and saunders, boat race mutiny, wrestlemania iii |
| 1987-04 | Done | 12 | 3 | *Head over Heels* | through the keyhole, maori venture grand national, arsenal league cup 1987, hagler leonard, diana broderip ward, the simpsons first short |
| 1987-05 | Done | 13 | 3 | *BMX Simulator* | curt hennig awa champion, davis johnson 1987, johnny logan hold me now, rita hayworth, coventry win fa cup, mathias rust |
| 1987-06 | Done | 7 | 3 | *Barbarian: The Ultimate Warrior* | thatcher third election, reagan tear down this wall, honky tonk man title, predator release, barbarian c64 top |
| 1987-07 | Done | 7 | 3 | *Metal Gear* | First WarGames, 5 Billion Day, Taiwan martial law, RoboCop, Madonna #1 |
| 1987-08 | Done | 7 | 3 | *Street Fighter* | Flight 255 survivor, Rudolf Hess death, Hungerford, Rick Astley debut, Bad |
| 1987-09 | Done | 4 | 3 | *The Legend of Zelda* | goiania accident, montreal protocol signed, star trek tng premiere, randy savage king ring |
| 1987-10 | Done | 6 | 3 | *Driller* | mega powers born, great storm michael fish, black monday crash, renegade ocean chart, bee gees you win again |
| 1987-11 | Done | 7 | 3 | *Dungeon Master* | enniskillen bombing, kings cross fire, survivor series debut, joe blade chart top, grand prix simulator top |
| 1987-12 | Done | 7 | 3 | *Mega Man* | INF Treaty, First Intifada, Final Fantasy, Out Run #1, Pet Shop Boys Xmas #1, Dona Paz |
| 1988-01 | Done | 6 | 3 | *Platoon* | perestroika effect, first royal rumble, chiang ching kuo death, belinda carlisle heaven, australian bicentenary |
| 1988-02 | Done | 8 | 3 | *Dragon Quest III: The Seeds of Salvation* | Hogan vs Andre, Red Dwarf, Eddie the Eagle, Kylie #1 |
| 1988-03 | Done | 5 | 3 | *Target: Renegade* | operation flavius, milltown cemetery attack, corporals killings, wrestlemania iv savage champion, aswad dont turn around |
| 1988-04 | Done | 5 | 3 | *Operation Wolf* | Geneva Accords, Totoro / Fireflies, Pet Shop Boys Heart #1, Aloha Flight 243, Celine Dion Eurovision |
| 1988-05 | Done | 5 | 3 | *MicroProse Soccer* | wimbledon crazy gang fa cup, soviet afghanistan withdrawal, section 28 passed, reagan gorbachev moscow, wet wet wet little help |
| 1988-06 | Done | 4 | 3 | *Altered Beast* | mandela tribute concert, who framed roger rabbit, euro 88 van basten volley, bros owe you nothing |
| 1988-07 | Done | 5 | 3 | *F-19 Stealth Fighter* | iran air 655, piper alpha disaster, die hard premiere, great american bash flair luger, glenn medeiros number one |
| 1988-08 | Done | 6 | 3 | *The NewZealand Story* | burma 8888 uprising, zia ul haq plane crash, iran iraq war ceasefire, yazz only way is up, summerslam inaugural |
| 1988-09 | Done | 4 | 3 | *R-Type* | seoul olympics open, ben johnson 100m doping, space shuttle discovery return, hollies miller lite number one |
| 1988-10 | Done | 6 | 3 | *Super Mario Bros. 3* | chile plebiscite no, sega mega drive japan, operation wolf release, daley thompson game, broadcast ban sinn fein |
| 1988-11 | Done | 5 | 3 | *Speedball* | Morris worm, George Bush election win, Buran space shuttle, Robin Beck Coke #1, Survivor Series Mega Powers |
| 1988-12 | Done | 5 | 3 | *Snatcher* | spitak armenia earthquake, clapham junction crash, operation wolf christmas number one, cliff richard mistletoe wine, lockerbie pan am 103 |
| 1989-01 | Done | 6 | 3 | *RoboCop* | emperor hirohito death, george bush inauguration, kylie jason especially for you, kegworth air disaster, royal rumble studd |
| 1989-02 | Done | 5 | 3 | *Strider* | salman rushdie fatwa, soviet afghan withdrawal complete, mega powers explode, first gps block ii satellite, marc almond gene pitney number one |
| 1989-03 | Done | 5 | 3 | *SimCity* | tim berners lee world wide web, exxon valdez oil spill, madonna like a prayer, soviet congress elections, jason donovan too many broken hearts |
| 1989-04 | Done | 5 | 3 | *Super Mario Land* | wrestlemania v mega powers explode, hillsborough disaster, tiananmen protests begin, game boy launch japan, the bangles eternal flame number one |
| 1989-05 | Done | 5 | 3 | *Populous* | hungary dismantles border fence, arsenal title anfield michael thomas, ric flair steamboat wrestlewar, ferry cross the mersey hillsborough single, indiana jones last crusade premiere |
| 1989-06 | Done | 5 | 3 | *Golden Axe* | tiananmen square massacre, solidarity polish election, batman movie premiere, soul ii soul back to life, jason donovan sealed with a kiss |
| 1989-07 | Done | 5 | 3 | *Tetris (Game Boy)* | seinfeld pilot broadcast, french revolution bicentenary, great american bash flair funk, lethal weapon 2 premiere, sonia youll never stop me number one |
| 1989-08 | Done | 5 | 3 | *Shadow of the Beast* | pan european picnic hungary, voyager 2 neptune flyby, marchioness disaster thames, summerslam 1989 hogan zeus, jive bunny swing the mood number one |
| 1989-09 | Done | 5 | 3 | *Batman: The Movie* | deal barracks bombing, black box ride on time number one, hurricane hugo carolinas, dead poets society uk release, sebastian coe world cup silver |
| 1989-10 | Done | 5 | 3 | *Prince of Persia* | leipzig monday demonstration, loma prieta earthquake, guildford four convictions quashed, halloween havoc thunderdome, jive bunny thats what i like |
| 1989-11 | Done | 6 | 3 | *Chase H.Q.* | fall of the berlin wall, velvet revolution prague, lisa stansfield all around the world number one, cobe satellite launched, survivor series 1989 |
| 1989-12 | Done | 5 | 3 | *The Revenge of Shinobi* | the simpsons premiere, romanian revolution execution ceausescu, starrcade 1989 future shock, operation just cause panama, band aid ii christmas number one |
| 1990-01 | Done | 5 | 3 | *Golden Axe (Mega Drive)* | manuel noriega surrenders, lithuania independence rally, royal rumble 1990 hogan warrior, burns day storm, kylie tears on my pillow |
| 1990-02 | Done | 5 | 3 | *Dragon Quest IV: Chapters of the Chosen* | nelson mandela released, buster douglas knocks out mike tyson, pale blue dot voyager 1, sinead oconnor nothing compares 2 u, wrestlewar 1990 horsemen turn on sting |
| 1990-03 | Done | 6 | 3 | *Turrican* | lithuania declares independence, poll tax riot london, namibia independence, pretty woman premiere, beats international dub be good to me |
| 1990-04 | Done | 5 | 3 | *Final Fantasy III* | wrestlemania vi ultimate challenge, hubble space telescope launch, twin peaks premiere, madonna vogue number one, earth day twentieth anniversary |
| 1990-05 | Done | 5 | 3 | *Kick Off 2* | boris yeltsin elected russian parliament, adamski seal killer number one, yemeni unification, back to the future part iii premiere, capital combat robocop wrestling |
| 1990-06 | Done | 5 | 3 | *Super Mario Bros. 3* | italia 90 world cup kicks off, total recall premiere, chemical weapons accord bush gorbachev, new order world in motion number one, elton john sacrifices healing hands |
| 1990-07 | Done | 7 | 3 | *Metal Gear 2: Solid Snake* | italia 90 semi final gazza, west germany wins world cup, three tenors debut rome, great american bash sting flair, roger waters the wall berlin |
| 1990-08 | Done | 5 | 3 | *Dr. Mario* | iraqi invasion of kuwait, un resolution 661 sanctions, operation desert shield begins, armenia declares independence, summerslam 1990 steel cage |
| 1990-09 | Done | 5 | 3 | *Wing Commander* | two plus four agreement signed, goodfellas cinema release, fresh prince of bel air premiere, the joker number one levis, washington national cathedral complete |
| 1990-10 | Done | 5 | 3 | *The Secret of Monkey Island* | german reunification day, mikhail gorbachev nobel peace prize, ghost cinema release uk, show me heaven maria mckee, halloween havoc 1990 sting sid |
| 1990-11 | Done | 6 | 3 | *Super Mario World* | Super Famicom launch in Japan, Margaret Thatcher resigns after 11 years, Undertaker debut at Survivor Series |
| 1990-12 | Done | 6 | 3 | *Commander Keen in Invasion of the Vorticons* | Channel Tunnel breakthrough under seabed, Home Alone UK release, Lech Wałęsa wins presidency, Tim Berners-Lee 1st WWW site |
| 1991-01 | Done | 5 | 3 | *Speedball 2: Brutal Deluxe* | vilnius tv tower crackdown, operation desert storm begins, iron maiden number one, royal rumble 1991 slaughter, siad barre overthrown somalia |
| 1991-02 | Done | 5 | 3 | *Lemmings* | Downing Street mortar attack, Lemmings released, Bart Simpson #1, WrestleWar (WarGames), Liberation of Kuwait |
| 1991-03 | Done | 9 | 3 | *Street Fighter II: The World Warrior* | birmingham six freed, poll tax scrapped, wrestlemania vii, street fighter ii arcade, clash number one |
| 1991-04 | Done | 4 | 3 | *Eye of the Beholder* | georgia declares independence, bangladesh cyclone 1991, tottenham arsenal fa cup semi, chesney fifth week |
| 1991-05 | Done | 5 | 3 | *Turrican II: The Final Fight* | Édith Cresson 1st French female PM, Tottenham win FA Cup, WCW SuperBrawl I, Rajiv Gandhi assassination, Red Star Belgrade European Cup |
| 1991-06 | Done | 5 | 3 | *Sonic the Hedgehog* | Boris Yeltsin elected Russian president, Mount Pinatubo eruption, South Africa repeals apartheid act, Sonic the Hedgehog launch, Slovenia/Croatia independence |
| 1991-07 | Done | 5 | 3 | *Final Fantasy IV* | Warsaw Pact dissolved, Michael Stich wins Wimbledon, Bryan Adams begins 16-week #1 run, WCW Great American Bash (Luger wins title), START I signed |
| 1991-08 | Done | 5 | 3 | *Road Rash* | Tim Berners-Lee publishes WWW on Usenet, August Coup in Moscow (Yeltsin on tank), Coup collapses & CPSU banned, Ukraine independence, SummerSlam 1991 (Match in Heaven) |
| 1991-09 | Done | 5 | 3 | *Sid Meier's Civilization* | baltic states independence saint petersburg, otzi iceman discovered, nirvana nevermind released, ric flair wwf debut, haitian coup aristide |
| 1991-10 | Done | 5 | 3 | *Another World* | Anita Hill testimony, Luby's massacre, WCW Halloween Havoc (Chamber of Horrors), Minnesota Twins World Series, Madrid Peace Conference |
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
| 1995-12 | Done | 8 | 3 | *Donkey Kong Country 2: Diddy's Kong Quest* | leeson jailed, earth song christmas, queen urges divorce, philip lawrence, rotblat nobel |
| 1996-01 | Done | 7 | 3 | *Duke Nukem 3D* | venables to quit england, scargill socialist labour, jesus to a child number one, maxwell brothers cleared, seven record opening |
| 1996-02 | Done | 7 | 4 | *Pocket Monsters Red and Green* | docklands bombing, jarvis cocker brits, diana agrees divorce, rail franchises begin, spaceman number one |
| 1996-03 | Done | 6 | 4 | *Civilization II* | dunblane massacre, bse cjd link, wrestlemania xii, how deep is your love, toy story record |
| 1996-04 | Done | 7 | 4 | *Resident Evil* | return of the mack, south east staffordshire, yorks divorce, new unitary authorities, john squire leaves roses |
| 1996-05 | Done | 6 | 4 | *UEFA Euro 96 England* | man united double, local elections hoddle, gina g number one, jon pertwee dies, slamboree 1996 |
| 1996-06 | Done | 7 | 4 | *Super Mario 64* | manchester bombing, euro 96 opens, england out on penalties, killing me softly, sex pistols reform |
| 1996-07 | Done | 7 | 4 | *Grand Prix 2* | dolly the sheep, bash at the beach 1996, shearer world record, forever love number one, olympic gold redgrave |
| 1996-08 | Done | 6 | 4 | *Quake* | oasis knebworth, wannabe number one, charles diana divorce, frank whittle dies, independence day record |
| 1996-09 | Done | 7 | 4 | *Nights into Dreams* | oasis mtv awards, ready or not number one, fall brawl 1996, changing rooms begins, harding labour donation |
| 1996-10 | Done | 8 | 4 | *Tomb Raider* | Buried Alive, Two Fat Ladies, Cullen Report, Newcastle 5-0, Spice Girls |
| 1996-11 | Done | 4 | 4 | *Crash Bandicoot* | Original C&VG November 1996 sample |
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
| 1998-01 | Done | 7 | 3 | *Resident Evil 2* | royal rumble austin, titanic uk release, clinton lewinsky denial, sonny bono death, lunar prospector launch |
| 1998-02 | Done | 7 | 3 | *Xenogears* | Nagano Olympics, Chumbawamba/Prescott, No Way Out, Celine Dion #1 |
| 1998-03 | Done | 5 | 3 | *Tenchu: Stealth Assassins* | oscars titanic sweep, wrestlemania xiv, lunar prospector water, run dmc number one, starcraft launch |
| 1998-04 | Done | 5 | 3 | *StarCraft* | Good Friday Agreement, George Michael arrest, Pol Pot death, Inferno Match |
| 1998-05 | Done | 8 | 3 | *Gran Turismo* | arsenal title adams, india nuclear tests, frank sinatra death, good friday referendum, euro convergence |
| 1998-06 | Done | 5 | 3 | *Unreal* | windows 98 launch, hell in a cell mankind, england argentina beckham, bwitched cest la vie, banjo kazooie n64 |
| 1998-07 | Done | 6 | 3 | *Banjo-Kazooie* | France World Cup, Saving Private Ryan, Festina scandal, Billie Piper record |
| 1998-08 | Done | 6 | 3 | *F-Zero X* | Omagh bombing, iMac G3, Clinton grand jury, Lock Stock, SummerSlam |
| 1998-09 | Done | 7 | 3 | *Metal Gear Solid* | metal gear solid, google incorporation, who wants to be a millionaire, mcgwire 62nd home run, tekken 3 eu release |
| 1998-10 | Done | 6 | 3 | *Fallout 2* | Pinochet arrest, Judgment Day, Game Boy Color, John Glenn, Cher Believe |
| 1998-11 | Done | 5 | 3 | *Half-Life* | Survivor Series Deadly Game, ISS Zarya launch |
| 1998-12 | Done | 6 | 3 | *The Legend of Zelda: Ocarina of Time* | zelda ocarina uk release, operation desert fox, clinton impeachment, crash bandicoot 3 warped, rock bottom buried alive |
| 1999-01 | Done | 8 | 3 | *Baldur's Gate* | euro launched, fingerpoke of doom, hoddle times interview, steps tragedy number one, league of gentlemen |
| 1999-02 | Done | 9 | 3 | *Metal Gear Solid* | clinton acquitted, macpherson report, hoddle sacked, king hussein dies, queer as folk |
| 1999-03 | Done | 10 | 3 | *Championship Manager 3* | nato bombs yugoslavia, wrestlemania xv, dusty springfield dies, stanley kubrick dies, round the world balloon |
| 1999-04 | Done | 10 | 3 | *Ridge Racer Type 4* | minimum wage, columbine, jill dando murdered, london nail bombs, lockerbie suspects |
| 1999-05 | Done | 7 | 3 | *Grand Theft Auto: London 1969* | devolved elections, owen hart dies, man utd treble, notting hill number one, no mercy manchester |
| 1999-06 | Done | 11 | 3 | *Driver* | napster, aitken jailed, nato suspends strikes, matrix number one, cricket world cup final |
| 1999-07 | Done | 8 | 3 | *Silent Hill* | scottish parliament opens, phantom menace record, sopranos channel 4, jfk jr dies, nick leeson home |
| 1999-08 | Done | 8 | 3 | *Command & Conquer: Tiberian Sun* | total eclipse, izmit earthquake, charles kennedy leader, tony martin shooting, summerslam |
| 1999-09 | Done | 9 | 3 | *Legacy of Kain: Soul Reaver* | patten report, segaworld closes, bowie hours download, futurama sky one, spaced begins |
| 1999-10 | Done | 9 | 3 | *Final Fantasy VIII* | ladbroke grove crash, dreamcast uk launch, rugby world cup, walking with dinosaurs, pakistan coup |
| 1999-11 | Done | 8 | 3 | *Soulcalibur* | house of lords act, lennox lewis undisputed, gary glitter jailed, survivor series, england scotland play off |
| 1999-12 | Done | 11 | 3 | *Quake III Arena* | yeltsin resigns, tomb raider last revelation, millennium prayer number one, ali sports personality century, armageddon |
| 2000-01 | Done | 9 | 3 | *Gran Turismo 2* | millennium bug, shipman convicted, aol time warner, manics number one, royal rumble |
| 2000-02 | Done | 10 | 3 | *The Sims* | stansted hijack, natwest takeover, charles schulz dies, stanley matthews dies, no way out |
| 2000-03 | Done | 11 | 3 | *Thief II* | pinochet leaves, playstation 2 japan, dotcom peak, putin elected, american beauty oscars |
| 2000-04 | Done | 9 | 3 | *WWF SmackDown!* | enigma stolen, wrestlemania 2000, papillon grand national, craig david, tony martin jailed |
| 2000-05 | Done | 12 | 3 | *Resident Evil – Code: Veronica* | livingstone elected mayor, iloveyou, rover sold, tate modern, gladiator, insurrextion earls court |
| 2000-06 | Done | 10 | 3 | *Colin McRae Rally 2.0* | blair women's institute, wobbly bridge, euro 2000, human genome draft, king of the ring |
| 2000-07 | Done | 10 | 3 | *Perfect Dark* | concorde crash, big brother begins, tiger woods open, goblet of fire, bash at the beach |
| 2000-08 | Done | 9 | 3 | *Deus Ex* | kursk, weakest link, nasty nick, groovejet, alec guinness dies, summerslam |
| 2000-09 | Done | 9 | 3 | *Tony Hawk's Pro Skater 2* | fuel protests, redgrave fifth gold, operation barras, mi6 rocket, unforgiven |
| 2000-10 | Done | 10 | 3 | *Command & Conquer: Red Alert 2* | hatfield crash, last mini, old wembley closes, milosevic overthrown, kurt angle champion |
| 2000-11 | Done | 10 | 3 | *The Legend of Zelda: Majora's Mask* | dome raid, bush v gore vote, playstation 2 uk, judith keppel, victor meldrew, damilola taylor |
| 2000-12 | Done | 10 | 3 | *Shenmue* | bush v gore, bob the builder number one, equitable life, rebellion sheffield, dome closes |
| 2001-01 | Done | 12 | 3 | *RuneScape* | itunes, eriksson starts, popstars, wikipedia, bush inaugurated, royal rumble, lockerbie verdict, dreamcast ends |
| 2001-02 | Done | 12 | 3 | *Phantasy Star Online* | corus cuts, ellen macarthur, foot-and-mouth, bradman, no way out, great heck crash |
| 2001-03 | Done | 12 | 3 | *Oni* | bamiyan buddhas, bluebird raised, eden project, mir, wwf buys wcw, gorillaz |
| 2001-04 | Done | 11 | 3 | *Black & White* | wrestlemania x-seven, who shot phil, red marauder, bridget jones, dennis tito, jedi census |
| 2001-05 | Done | 10 | 3 | *Alone in the Dark: The New Nightmare* | insurrextion, ronnie biggs, douglas adams, liverpool treble, prescott punch |
| 2001-06 | Done | 12 | 3 | *Operation Flashpoint: Cold War Crisis* | nepal royal family, general election, game boy advance, king of the ring, shrek, lions |
| 2001-07 | Done | 12 | 3 | *Gran Turismo 3: A-Spec* | ivanisevic, the office, archer jailed, genoa, invasion, brass eye |
| 2001-08 | Done | 11 | 3 | *Max Payne* | st mary's stadium, 21 seconds, summerslam, butcher 173, air transat glider, aaliyah |
| 2001-09 | Done | 12 | 3 | *Mario Kart: Super Circuit* | germany 1 england 5, september 11, duncan smith, unforgiven, kylie |
| 2001-10 | Done | 12 | 3 | *Grand Theft Auto III* | beckham v greece, afghanistan, railtrack, no mercy, ipod, windows xp |
| 2001-11 | Done | 12 | 3 | *Silent Hill 2* | psni, concorde returns, fall of kabul, xbox, harry potter, survivor series, george harrison |
| 2001-12 | Done | 11 | 3 | *Devil May Cry* | enron, segway, vengeance, tower of pisa, fellowship of the ring, only fools and horses |
| 2002-01 | Done | 12 | 3 | *Advance Wars* | euro cash, imac g4, guantanamo bay, aaliyah george harrison, jeff astle, axis of evil |
| 2002-02 | Done | 12 | 3 | *Rez* | princess margaret, pop idol will young, steven bradbury, john thaw, curling gold, spike milligan |
| 2002-03 | Done | 12 | 3 | *Halo: Combat Evolved* | xbox europe, wrestlemania x8, milly dowler, oscars 2002, dudley moore, queen mother |
| 2002-04 | Done | 12 | 3 | *Dungeon Siege* | queen mother funeral, beckham metatarsal, bend it like beckham, london marathon radcliffe, le pen run off, lisa lopes |
| 2002-05 | Done | 12 | 3 | *The Elder Scrolls III: Morrowind* | hangus the monkey, barbara castle, gamecube europe, potters bar crash, zidane volley, roy keane saipan |
| 2002-06 | Done | 12 | 3 | *Medal of Honor: Frontline* | party at the palace, england beat argentina, lewis tyson, spider man 2002, ronaldinho seaman, world cup final 2002 |
| 2002-07 | Done | 12 | 3 | *Warcraft III: Reign of Chaos* | uberlingen collision, steve fossett, thatcher statue, wimbledon 2002, rio ferdinand, commonwealth games manchester |
| 2002-08 | Done | 12 | 3 | *Mafia* | barrow legionnaires, soham, european floods, im a celebrity, summerslam 2002, earth summit 2002 |
| 2002-09 | Done | 8 | 3 | *Battlefield 1942* | atomic kitten tide, signs, countryside march, september dossier, currie major, ryder cup 2002 |
| 2002-10 | Done | 13 | 3 | *Super Mario Sunshine* | bali bombings, radcliffe chicago, stormont suspended, rooney arsenal, moscow theatre siege, washington snipers |
| 2002-11 | Done | 13 | 3 | *Grand Theft Auto: Vice City* | burrell trial, lonnie donegan, firefighters strike, myra hindley, chamber of secrets, prestige oil spill |
| 2002-12 | Done | 10 | 3 | *The Getaway* | cowgate fire, miss world 2002, cheriegate, two towers, girls aloud, joe strummer |
| 2003-01 | Done | 12 | 3 | *The Sims* | blind date cilla quits, roy jenkins, maurice gibb, stephen oake, 8 mile, serena slam |
| 2003-02 | Done | 13 | 3 | *Command & Conquer: Generals* | columbia disaster, living with michael jackson, tatu, dolly dies, anti war march, congestion charge |
| 2003-03 | Done | 12 | 3 | *Metroid Prime* | barry sheene, sars, richard hillman canal, robin cook resigns, iraq invasion, cricket world cup |
| 2003-04 | Done | 11 | 3 | *Tom Clancy's Splinter Cell* | millionaire major, firdos square, radcliffe world record, human genome, ronaldo old trafford, itunes store |
| 2003-05 | Done | 13 | 3 | *The Legend of Zelda: The Wind Waker* | mission accomplished, x2, fa cup final, jemini nul points, mccartney red square, gilligan report |
| 2003-06 | Done | 12 | 3 | *SOCOM: U.S. Navy SEALs* | gregory peck, twenty20, bring me to life, order of the phoenix, lewis klitschko, majar al kabir |
| 2003-07 | Done | 11 | 3 | *EyeToy: Play* | abramovich chelsea, federer wimbledon, bijani twins, crazy in love, david kelly, ben curtis open |
| 2003-08 | Done | 13 | 3 | *Soulcalibur II* | hutton inquiry, pirates of the caribbean, hottest day, northeast blackout, idi amin, ronaldo debut |
| 2003-09 | Done | 12 | 3 | *Star Wars: Knights of the Old Republic* | bullring, david blaine box, dizzee rascal mercury, anna lindh, johnny cash, where is the love |
| 2003-10 | Done | 11 | 3 | *Max Payne 2: The Fall of Max Payne* | derren brown roulette, schwarzenegger governor, finding nemo, kill bill, shenzhou 5, concorde last flights |
| 2003-11 | Done | 11 | 3 | *Mario Kart: Double Dash!!* | brookside ends, michael howard leader, section 28, istanbul bombs, michael jackson arrested, rugby world cup |
| 2003-12 | Done | 13 | 3 | *Deus Ex: Invisible War* | saddam captured, soham verdict, return of the king, mad world, beagle 2, the office special |
| 2004-01 | Done | 11 | 3 | *Need for Speed: Underground* | spirit mars, queen mary 2, shipman dead, opportunity mars, mydoom, hutton report |
| 2004-02 | Done | 11 | 3 | *Final Fantasy X-2* | super bowl, facebook, morecambe bay, tebay, sex and the city ends, return of the king oscars |
| 2004-03 | Done | 12 | 3 | *Far Cry* | rosetta, madrid bombs, wrestlemania xx, dasani, peter ustinov, ireland smoking ban |
| 2004-04 | Done | 12 | 3 | *Painkiller* | gmail, shaun of the dead, lara 400, norris mcwhirter, gherkin, abu ghraib |
| 2004-05 | Done | 12 | 3 | *SingStar* | eu enlargement, stockline, piers morgan sacked, arsenal invincibles, strictly begins, purple flour |
| 2004-06 | Done | 10 | 3 | *Driv3r* | prisoner of azkaban, ronald reagan, transit of venus, ray charles, ukip europe, spaceshipone |
| 2004-07 | Done | 13 | 3 | *Spider-Man 2* | cassini saturn, marlon brando, shrek 2, sharapova, greece euro 2004, francis crick |
| 2004-08 | Done | 12 | 3 | *Doom 3* | nadia big brother, athens opening, boscastle, google shares, pinsent fourth, kelly holmes |
| 2004-09 | Done | 11 | 3 | *The Sims 2* | beslan, batman palace, hunt commons, ryder cup 2004, brian clough, american idiot |
| 2004-10 | Done | 12 | 3 | *Grand Theft Auto: San Andreas* | first parkrun, x prize won, ken bigley, christopher reeve, john peel, hobbit |
| 2004-11 | Done | 13 | 3 | *Half-Life 2* | bush re elected, ufton nervet, fred dibnah, halo 2, yasser arafat, orange revolution |
| 2004-12 | Done | 10 | 3 | *Prince of Persia: Warrior Within* | incredibles, dimebag darrell, band aid 20, millau viaduct, northern bank, tsunami |
| 2005-01 | Done | 10 | 3 | *Resident Evil 4* | carlisle floods, jerry springer opera, ipod shuffle, prince harry costume, huygens titan, iraq election |
| 2005-02 | Done | 11 | 3 | *Mercenaries: Playground of Destruction* | ellen macarthur, arthur miller, youtube begins, hariri killed, kyoto, hunting ban |
| 2005-03 | Done | 10 | 3 | *Gran Turismo 4* | globalflyer, dave allen, school dinners, amarillo, doctor who returns, james callaghan |
| 2005-04 | Done | 9 | 3 | *Lego Star Wars: The Video Game* | john paul ii, bowyer dyer, wrestlemania 21, piano man, rover collapse, charles camilla |
| 2005-05 | Done | 11 | 3 | *Forza Motorsport* | election 2005, galloway bethnal green, glazer united, revenge of the sith, istanbul, crazy frog |
| 2005-06 | Done | 9 | 3 | *Battlefield 2* | apple intel, anne bancroft, michael jackson trial, batman begins, murray arrives, richard whiteley |
| 2005-07 | Done | 13 | 3 | *God of War* | live 8, london wins 2012, london bombings, half blood prince, edward heath, de menezes |
| 2005-08 | Done | 8 | 3 | *Brian Lara International Cricket 2005* | charlie factory, robin cook, edgbaston, gaza withdrawal, mo mowlam, katrina |
| 2005-09 | Done | 9 | 3 | *Fahrenheit* | healy england, ipod nano, ashes won, simon wiesenthal, walter wolfgang, danish cartoons |
| 2005-10 | Done | 9 | 3 | *Nintendogs* | ronnie barker, kashmir earthquake, harold pinter nobel, saddam trial, rosa parks, french riots |
| 2005-11 | Done | 10 | 3 | *Mario Kart DS* | ninety days, eddie guerrero, goblet of fire, merkel chancellor, xbox 360, george best |
| 2005-12 | Done | 9 | 3 | *Call of Duty 2* | cameron leader, narnia film, routemaster, richard pryor, buncefield, elton david |
| 2006-01 | Done | 14 | 3 | *Dead or Alive 4* | sago mine, charles kennedy resigns, life on mars, new horizons launch, thames whale, arctic monkeys album |
| 2006-02 | Done | 10 | 3 | *Shadow of the Colossus* | red sea ferry, betty friedan, freddie laker, cheney shoots friend, rudman skeleton, securitas robbery |
| 2006-03 | Done | 12 | 3 | *The Elder Scrolls IV: Oblivion* | crash beats brokeback, john profumo, milosevic dies, drug trial, jimmy johnstone, twitter |
| 2006-04 | Done | 10 | 3 | *Guitar Hero* | wrestlemania 22, da vinci code trial, numbersixvalverde, crazy downloads, provenzano caught, muriel spark |
| 2006-05 | Done | 11 | 3 | *Hitman: Blood Money* | highbury last day, gerrard final, david sharp everest, arsenal in paris, da vinci code film, lordi eurovision |
| 2006-06 | Done | 9 | 3 | *Dr Kawashima's Brain Training* | forest gate raid, zarqawi killed, wags of baden baden, one night stand 2006, top of the pops axed, three yellow cards |
| 2006-07 | Done | 12 | 3 | *Prey* | fred trueman, rooney winked at, syd barrett, zidane headbutt, lebanon war, yo blair |
| 2006-08 | Done | 10 | 3 | *Cars* | tommy sheridan, liquid bombs, gunter grass, oval forfeit, natascha kampusch, pluto demoted |
| 2006-09 | Done | 11 | 3 | *Dead Rising* | steve irwin, blair to go, pope at regensburg, lonelygirl15, the queen, hammond crash |
| 2006-10 | Done | 9 | 3 | *Canis Canem Edit* | amish school, anna politkovskaya, north korea bomb, google buys youtube, beetham tower, farepak |
| 2006-11 | Done | 10 | 3 | *Gears of War* | borat, desert orchid, casino royale, ferenc puskas, litvinenko, harmison first ball |
| 2006-12 | Done | 10 | 3 | *Wii Sports* | wii launch, pinochet dies, leona lewis, joseph barbera, ipswich murders, james brown |
| 2007-01 | Done | 9 | 3 | *Lost Planet: Extreme Condition* | magnus magnusson, iphone shown, shilpa shetty big brother, msc napoli, clive goodman jailed, royal rumble 2007 |
| 2007-02 | Done | 9 | 3 | *Crackdown* | bernard matthews flu, ian richardson, grace kelly mika, britney shaves head, hot fuzz, grayrigg |
| 2007-03 | Done | 9 | 3 | *S.T.A.L.K.E.R.: Shadow of Chernobyl* | john inman, alan johnston taken, scooch win, bob woolmer, sailors taken, paisley and adams |
| 2007-04 | Done | 11 | 3 | *God of War II* | battle of the billionaires, mr beans holiday, life on mars ends, virginia tech, boris yeltsin, alan ball |
| 2007-05 | Done | 8 | 3 | *Spider-Man 3* | madeleine mccann, snp wins, sarkozy, serbia wins, first new wembley final, cutty sark fire |
| 2007-06 | Done | 8 | 3 | *Tomb Raider: Anniversary* | umbrella number one, bernard manning, summer floods, blair goes brown comes, tiger tiger, glasgow airport |
| 2007-07 | Done | 11 | 3 | *Pokémon Diamond and Pearl* | concert for diana, smoking ban, tour starts in london, july floods, deathly hallows, simpsons movie |
| 2007-08 | Done | 6 | 3 | *BioShock* | foot and mouth, tony wilson, robyn number one, bourne ultimatum, rhys jones, summerslam 2007 |
| 2007-09 | Done | 10 | 3 | *Halo 3* | luciano pavarotti, atonement, anita roddick, northern rock, colin mcrae, mourinho goes |
| 2007-10 | Done | 10 | 3 | *Portal* | no mercy 2007, in rainbows, doris lessing, deborah kerr, cueto was in, hamilton one point |
| 2007-11 | Done | 11 | 3 | *Super Mario Galaxy* | calzaghe kessler, st pancras, survivor series 2007, two discs, england out of the euros, evel knievel |
| 2007-12 | Done | 11 | 3 | *Uncharted: Drake's Fortune* | canoe man, hatton mayweather, led zeppelin o2, ike turner, capello, benazir bhutto |
| 2008-01 | Done | 9 | 3 | *Burnout Paradise* | edmund hillary, flight 38, bobby fischer, heath ledger, royal rumble 2008, jeremy beadle |
| 2008-02 | Done | 8 | 3 | *Devil May Cry 4* | cloverfield, hd dvd gives up, castro steps down, northern rock nationalised, market rasen, harry in afghanistan |
| 2008-03 | Done | 9 | 3 | *Gran Turismo 5 Prologue* | duffy mercy, shannon matthews, wales grand slam, arthur c clarke, terminal 5, wrestlemania 24 |
| 2008-04 | Done | 9 | 3 | *Grand Theft Auto IV* | grand national, charlton heston, olympic torch, mark speight, mario kart wii, humphrey lyttelton |
| 2008-05 | Done | 12 | 3 | *Race Driver: GRID* | boris johnson mayor, cyclone nargis, man utd league title, sichuan earthquake, fa cup portsmouth, champions league final moscow |
| 2008-06 | Done | 10 | 3 | *Metal Gear Solid 4: Guns of the Patriots* | yves saint laurent, bo diddley, david davis resigns, bill gates leaves, mandela 90th concert, euro 2008 final |
| 2008-07 | Done | 14 | 3 | *Soulcalibur IV* | operation jaque, nadal federer final, hamilton silverstone, mamma mia film, iphone 3g app store, the dark knight |
| 2008-08 | Done | 12 | 3 | *Braid* | barry george acquitted, aleksandr solzhenitsyn, beijing opening, russia georgia war, usain bolt beijing, olympics gold rush |
| 2008-09 | Done | 12 | 3 | *Spore* | robinho man city, large hadron collider, sex on fire, lehman brothers, richard wright, paul newman |
| 2008-10 | Done | 10 | 3 | *Fallout 3* | mandelson returns, no mercy, spotify, bank rescue, icelandic banks, levi stubbs |
| 2008-11 | Done | 12 | 3 | *LittleBigPlanet* | hamilton world champion, barack obama, reg varney, john sergeant strictly, mumbai attacks, woolworths goes under |
| 2008-12 | Done | 14 | 3 | *Prince of Persia* | lapland new forest, oliver postgate, bernie madoff, kathy staff, hallelujah christmas number one, harold pinter |
| 2009-01 | Done | 12 | 3 | *Skate 2* | dave dee, david vine, patrick mcgoohan, miracle on the hudson, tony hart, obama inauguration |
| 2009-02 | Done | 10 | 3 | *Street Fighter IV* | february snow, calzaghe retires, no way out 2009, the fear, slumdog oscars, wendy richard |
| 2009-03 | Done | 9 | 3 | *Resident Evil 5* | this is it, mandelson custard, kepler, red nose day 2009, ireland grand slam, jade goody |
| 2009-04 | Done | 13 | 3 | *The Chronicles of Riddick: Assault on Dark Athena* | mon mome, wrestlemania 25, bob quick, maersk alabama, susan boyle, horrible histories |
| 2009-05 | Done | 12 | 3 | *Plants vs. Zombies* | expenses, star trek, eurovision 2009, gurkhas, champions league 2009, fa cup 2009 |
| 2009-06 | Done | 10 | 3 | *The Sims 3* | david carradine, euro elections 2009, extreme rules 2009, steve race, farrah fawcett, michael jackson dies |
| 2009-07 | Done | 12 | 3 | *Wii Sports Resort* | mollie sugden, federer roddick, fourth plinth, tom watson, harry patch, bobby robson |
| 2009-08 | Done | 11 | 3 | *Batman: Arkham Asylum* | john hughes, les paul, bolt 958, bloodgate, ashes 2009, oasis split |
| 2009-09 | Done | 12 | 3 | *The Beatles: Rock Band* | derren brown lottery, turing apology, breaking point 2009, keith floyd, patrick swayze, staffordshire hoard |
| 2009-10 | Done | 13 | 3 | *Uncharted 2: Among Thieves* | hell in a cell 2009, obama nobel, lou albano, balloon boy, beach ball goal, button champion |
| 2009-11 | Done | 8 | 3 | *Call of Duty: Modern Warfare 2* | haye valuev, edward woodward, hand of henry, cumbria floods, survivor series 2009, jedward |
| 2009-12 | Done | 12 | 3 | *The Legend of Zelda: Spirit Tracks* | richard todd, teletext ends, avatar, wogan last breakfast, rage christmas number one, end of time |
| 2010-01 | Done | 13 | 3 | *Bayonetta* | burj khalifa, big freeze 2010, chris evans breakfast, bill mclaren, ipad announced, royal rumble 2010 |
| 2010-02 | Done | 13 | 3 | *Heavy Rain* | cadbury kraft, john terry captain, helping haiti, lionel jeffries, eastenders live, amy williams gold |
| 2010-03 | Done | 10 | 3 | *God of War III* | save 6 music, michael foot, alice in wonderland, hurt locker oscars, harry carpenter, wrestlemania 26 |
| 2010-04 | Done | 12 | 3 | *Tom Clancy's Splinter Cell: Conviction* | eleventh hour, malcolm mclaren, dont push it, frome hoard, ash cloud, leaders debate |
| 2010-05 | Done | 11 | 3 | *Red Dead Redemption* | coalition, ronnie james dio, ashes to ashes ends, gary coleman, lena eurovision, dennis hopper |
| 2010-06 | Done | 9 | 3 | *Super Mario Galaxy 2* | the nexus, vuvuzelas, frank sidebottom, isner mahut, iphone 4, lampard ghost goal |
| 2010-07 | Done | 11 | 3 | *Limbo* | world cup final 2010, paul the octopus, inception, toy story 3, alex higgins, sherlock begins |
| 2010-08 | Done | 10 | 3 | *Mafia II* | chile miners trapped, jimmy reid, summerslam 2010, the expendables, big brother ends channel 4, spot fixing |
| 2010-09 | Done | 9 | 3 | *Halo: Reach* | blair memoir, george michael jailed, night of champions 2010, ed miliband leader, downton abbey begins, tony curtis |
| 2010-10 | Done | 14 | 3 | *Fallout: New Vegas* | hell in a cell 2010, norman wisdom, ryder cup 2010, graphene nobel, chile miners rescued, the social network |
| 2010-11 | Done | 10 | 3 | *Gran Turismo 5* | kinect, take that progress, william kate engaged, deathly hallows part 1, survivor series 2010, leslie nielsen |
| 2010-12 | Done | 13 | 3 | *World of Warcraft: Cataclysm* | coronation street live, matt cardle, coldest december, elisabeth beresford, ashes retained, bobby farrell |

## 1992 sourcing note
From 1992 onward, games and cinema chart sections list only sourced No. 1s (games by format from the Wikipedia *1992 in video games* table, which cites CVG, Mean Machines and Amiga Power; cinema by week from *List of 1992 box office number-one films in the United Kingdom*). Music keeps the Official Charts top 5.

## 1993–1995 sourcing note
- 1993: *1993 in video games* has no UK monthly chart, so the games section shows the US Babbage's best-seller by format (labelled as such). December's news notes the UK top-selling game of the year.
- 1994: games section is the single HMV all-formats UK No. 1 per month (via CVG), plus UK arcade No. 1s (dedicated cabinet and PCB, via Edge/CVG) for February–October.
- 1995: games charts are the top 5 of CVG's "Chart Attack with HMV" all-formats chart, read from the retrocdn.net scans (April is the Gallup/ELSPA cartridge top 10, the only chart printed that issue). Month = the issue's cover month, following Wikipedia's 1994 table. (All of 1995 was replaced in v3.6.)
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
- May 1996 now has a spotlight, *UEFA Euro 96 England*.
- The date in each section heading is the date of the archived Teletext page. Full source list, with fallbacks and rejected sources: games-chart-sources.md in the Claude project files.

## v3.5 cinema update (22/12/2026; replaces the cinema notes above)
- All 139 months now show the UK top 5 for the first weekend of the month, replacing the unlinked top 3s (69 months) and the Wikipedia weekly No. 1s (70 months).
- The figures come from a supplied file that credits 25thframe.co.uk. The 25thframe pages themselves were not opened for this update, so the entries are not verified line by line. The site has given permission for its charts to be used; read its pages at a gentle pace.
- The file's links pointed to the 1st of each month. They were rebuilt to the weekend's Friday, following the site's URL pattern, and not opened.
- Checks: dates, ranking order, week counts and running totals agree across months; 119 of 139 No. 1s match Wikipedia's weekly lists. The other 20 carry a note in their source line: 07/1987, 09/1987, 11/1987, 12/1987, 03/1988, 05/1989, 09/1989, 07/1990, 02/1992, 03/1994, 04/1994, 01/1995, 03/1995, 05/1995, 06/1995, 06/1996, 01/1997, 02/1997, 04/1997, 10/1998.
- Titles were tidied (missing apostrophes, capitals) and reissues marked. Figures before 1997 are approximate, according to the file.

## v3.6: 1999 added, older months audited (22/12/2026; replaces the chart notes above where they differ)
- **1999:** 108 stories, 12 spotlights and 36 charts. Music is the Official Charts top 5, games the ELSPA / Chart-Track top 5 from *Digitiser*, cinema the 25thframe top 5 for the first weekend of the month. All 12 cinema No. 1s match Wikipedia's list.
- **Games charts, June 1987 to December 1991:** the earlier unlinked lists were replaced by Gallup top 5s transcribed from period magazines and newspapers at computerhits.org. Each links to its own page.
- **Games charts, 1994, 1995 and 1998:** now the top 5 from dated *Digitiser* Teletext pages, so the heading date is the chart's real date and the cover-month question no longer applies. In March 1995 *Starwing* shared fifth place with *NBA Jam TE*; only *Starwing* is shown. The 1994 arcade No. 1s stay.
- **Music charts, June 1987 to December 1991 and 1998:** replaced with dated Official Charts top 5s; many of the earlier lists did not match.
- **News dates, 1987 to 1991 and 1998:** about 30 stories were moved to the date the source gives (some to a neighbouring month), dead or wrong links were replaced, and three stories were removed: *Target: Renegade*'s chart claim and the Hubble anniversary (no source), and Ford buying Volvo (it was January 1999, where it now is).
- **Review scores and quotes, 1987 to 1991, 1998 and October 1996:** removed from the spotlights. Only about 8 of 70 scores matched a source and none of the quotes could be traced. The rest of the earlier spotlight prose has not been checked line by line.
- **Cinema, the 20 No. 1 mismatches:** nine corrected (03/1994, 04/1994, 01/1995, 03/1995, 05/1995, 06/1995, 01/1997, 02/1997, 04/1997), where *Screen International* or *Variety* figures cited on Wikipedia showed the page to be wrong. 25thframe's January 1997 pages run a week behind *Screen International*. Eleven kept, each with a note in its source line: 07/1987, 09/1987, 11/1987, 12/1987, 03/1988, 05/1989, 09/1989, 07/1990, 02/1992, 06/1996, 10/1998. 25thframe calls its figures before 1997 approximate, and Wikipedia's editors distrust them, so treat grosses before 1997 as a rough guide.
- **1996 spotlights:** ordered by European release where that avoided a clash. July is now *Grand Prix 2*, September *Nights into Dreams*, November *Crash Bandicoot*; *Red Alert* appears once, in December. US PC Data claims were removed from *Civilization II* and *Red Alert*.
- **June 1995:** *A Final Unity* keeps its place, with both dates given (North America 30 June, UK 7 July 1995). Uncited sales claims were removed.
- **November 1996:** the music chart, which had no source, is now the Official Charts top 5 for 17 to 23 November. Its four news stories still come from the supplied magazine page.
- August 1993 does have a spotlight, *Jurassic Park*; earlier notes saying otherwise were out of date.

## v3.7: 2000 added (22/12/2026)
- **2000:** 119 stories, 12 spotlights and 36 charts. The older 151 months are unchanged.
- **Music:** Official Charts top 5 for a mid-month week. April's No. 1 is credited to Coco vs Fragma, as Official Charts has it.
- **Games:** ELSPA / Chart-Track "Leisure Software All Formats" top 5 from dated *Digitiser* Teletext pages at superpage58.com. In 2000 the chart is on page 486 on weekdays, not on Saturdays.
- **Cinema:** 25thframe top 5 for the first full weekend. All 12 No. 1s and grosses match Wikipedia's weekly list.
- **News:** details were checked against opened source pages. Three points where sources differ: *Big Brother* began on 18 July (Wikipedia's British television list says 14 July), John Gielgud was 96 (its UK list says 94), and the AOL and Time Warner price is left out because figures vary.
- **For human review:** no low-confidence items. 15 wrestling stories, at least one a month: Royal Rumble, No Way Out, Uncensored, WrestleMania 2000, Backlash, Insurrextion, Judgment Day, King of the Ring, Bash at the Beach, SummerSlam, Unforgiven, No Mercy, Survivor Series, Rebellion and Armageddon.

## v3.8: articles lengthened, 1989 to 1997, 1999 and 2000 (23/12/2026)
- **806 news stories** under 60 words were rewritten, from an average of 33 words to 96. January 1988 (76 to 84 words) was the yardstick. No news story in the archive is now under 60 words. 1987, 1988 and 1998 were already long enough and are unchanged.
- **85 spotlights** had their gameplay paragraph lengthened. Charts are unchanged.
- **Sources:** written mainly from the Wikipedia article each story links to, read from the Wikimedia dump. Names and numbers were then compared with those pages by script, and the ones not found there were reviewed by eye. Some linking details (who somebody was, what happened later) are general knowledge and are not on the linked page.
- **Dates corrected:** Kevin Keegan left Newcastle on 8 January 1997 (was 5 January), the first Heathrow mortar attack was on 9 March 1994 (was 8 March), and the South East Staffordshire by-election was on 11 April 1996 (was 16 April). A saved copy of one of those three stories may need saving again.
- **Facts corrected:** Armenia declared sovereignty, not independence, in August 1990; *Saviour's Day* was Cliff Richard's 13th No. 1, not his 14th; Edberg, not Becker, was the world No. 1 before the 1991 Wimbledon final. Eleven article links that went to the wrong page or a list of pages now go to the right one.

## v3.9: older spotlights and longer stories fact-checked (23/12/2026)
- **67 older spotlights** (June 1987 to December 1991, and all of 1998) were checked line by line and rewritten from their own Wikipedia articles, as the earlier text held many details no source supports. Developers, directors, platforms and links were corrected too.
- **Spotlights moved** to the month their game came out: *Driller* (Oct 1987), *Dungeon Master* (Nov 1987), *Operation Wolf*, *MicroProse Soccer*, *Altered Beast*, *F-19 Stealth Fighter*, *The NewZealand Story*, *R-Type*, *Speedball* and *Snatcher* (1988), *Shadow of the Beast*, *Batman: The Movie*, *Prince of Persia* and *The Revenge of Shinobi* (1989), *Civilization* and *Another World* (1991), *Tenchu*, *StarCraft*, *Unreal*, *Banjo-Kazooie* and *F-Zero X* (1998). *F-19 Stealth Fighter* and *Dungeon Master* still sit a little outside their release dates; the text gives the real ones.
- **806 stories lengthened in v3.8** were read against their linked pages and about 430 further ones. Details found on no page were cut or replaced in 55 stories. One was plainly wrong: in the 1990 BSE story the minister's daughter turned the burger down, and he ate it.
- **Source links:** about 300 stories now carry an `also` list of the further Wikipedia pages that back their details, shown as extra links under the story. Stories sourced to a list or year page also link to their subject's own article.
- **34 medium-confidence stories** were checked against a second source; 33 are now high. *My Girl* (February 1992) stays medium, because two charts differ by a week on when it reached No. 1. *Virtua Fighter* (October 1993) was reworded, as that month was only its American trade-show debut.
- **Four November 1996 stories** that rested on a magazine page now have opened sources and are marked high.
- **News stories of 1987, 1988 and 1998** (182) were then checked for detail as well, not only for dates; 179 were reworded. Most lost invented reactions or colour that no page supports. Clear errors put right: *Grand Prix Simulator* was by the Oliver Twins, not the Darling brothers; the Dona Paz toll; Ted Hughes died of a heart attack in hospital; The Undertaker won *Fully Loaded* with a Tombstone; *C'est la Vie* went in at No. 1 on 31 May, not 7 June; *No Matter What* was not the best-selling single of 1998 (*Believe* was); Lunar Prospector had six instruments; the Japanese Dreamcast did not have a 56k modem; the Good Friday Agreement was not signed at Stormont Castle. A last pass took every linking detail added in the rewrite and either found it on a page (extra pages are linked under the story) or cut it, about 25 changes; it also corrected the number of children killed on Iran Air Flight 655 (65, not 66).
- **Limits:** the check was sentence by sentence, mostly against Wikipedia, with pattern searches for names and numbers. Wry comments were left alone.

## v3.10: 1992 games charts (23/12/2026; replaces the games part of the 1992 sourcing note)
- **Every month of 1992 now has two games charts**, in place of the No. 1s by format: a UK computer games top 5 and a UK cartridge top 5, both compiled by Gallup. The cartridge chart counts each format separately, so a game can appear more than once.
- **Computer charts:** transcribed at computerhits.org. January to March come from *Games-X* and April to July and November from *Computer Trade Weekly*. August, September, October and December come from the Retro Game Charts blog. August and December are not limited to full-price games.
- **Cartridge charts:** transcribed at retrogamecharts.blogspot.com, which names Gallup / ELSPA but not the publication it copied from. *Mega*'s printed Gallup chart (November 1992 issue) lists the same five Mega Drive games in the same order as the blog's chart for 29 August. The other weeks have no printed copy checked.
- **Weeks were chosen to avoid slips on the blog.** It lists *Super Mario Land 2* in July to September, before its release (*Mean Machines* shows it was the first game), and *Rescue Rangers* as a Game Boy game in mid-March (it was on the NES). So March uses the week to 7 March, and September's cartridge chart is the week to 19 September while its computer chart is the week to 5 September.
- **March 1992 spotlight:** the line about *QuackShot* topping the Mega Drive chart now credits *Mean Machines*, as Gallup's chart had *RoboCod* higher.
- **Layout:** long source links under a chart now wrap instead of running off the page.

## v3.11: January 1993 games chart and refreshed monthly files (23/12/2026)
- **January 1993:** the games chart is now the Gallup cartridge top 5 for the week to 16 January, from retrogamecharts.blogspot.com, in place of one shop's list (Virgin Games Centre). It was checked against *Mega*'s printed Gallup Mega Drive chart (April 1993 issue), which has the same three Mega Drive games in the same order. February 1993 still uses the Virgin list.
- **Monthly files:** all 163 files in `data/` were rewritten from `bundle.js`, so the two match again and `scripts/validate.ps1` is safe to run. Any later change to `bundle.js` must be made in `data/` too.

## v3.12: 2001 added, and February 1993 games chart (24/12/2026)
- **February 1993:** the games chart is now the Gallup cartridge top 5 for the week to 20 February, from retrogamecharts.blogspot.com, in place of one shop's list (Virgin Games Centre). It agrees with the blog's separate Mega Drive and SNES charts for that week and with the "last week" columns of the charts for 27 February. *Mega*'s printed Gallup chart (May 1993 issue, monthly) also has *PGA Tour Golf II* new at No. 1 and the same other Mega Drive games in its top 5, in a different order.
- **2001:** 139 stories, 12 spotlights and 36 charts. Apart from February 1993, the older 163 months are unchanged.
- **Music:** Official Charts top 5 for a mid-month week. Its September page misprints N-Trance's *Set You Free* as "Reset You Free".
- **Games:** ELSPA / Chart-Track "Leisure Software All Formats" top 5 from dated *Digitiser* Teletext pages at superpage58.com, page 486 on weekdays (page 487 in November and December). Two titles are given their proper names: *Mario Kart Advance* is *Mario Kart: Super Circuit*, and *Alone in the Dark 4* is *The New Nightmare*. In October the all-formats page prints *Code: Veronica* as PlayStation / Dreamcast; the console page of the same day has PlayStation 2 / Dreamcast, which is right and is used here.
- **Cinema:** 25thframe top 5 for the first full weekend. All 12 No. 1s and grosses match Wikipedia's weekly list.
- **News:** written from opened source pages, mostly Wikipedia read from the Wikimedia dump. Every sentence of the 139 stories and 12 spotlights was then checked against those pages. Details found on no page, about 60 in 48 pieces, were cut or reworded, so no linking detail rests on general knowledge. Further source pages are linked under the story. Wry comments were left alone.
- **Where sources differ:** the Ealing bomb is dated 3 August, as its own article has it (the BBC bomb article says 2 August). Audience figures for the Christmas *Only Fools and Horses* differ slightly, so the text says more than 21 million.
- **For human review:** no low-confidence items. 12 wrestling stories, at least one a month: Royal Rumble, No Way Out, the sale of WCW, WrestleMania X-Seven, Insurrextion, King of the Ring, Invasion, SummerSlam, Unforgiven, No Mercy, Survivor Series and Vengeance.

## v3.13: 2002 added (24/12/2026)
- **2002:** 140 stories, 12 spotlights and 36 charts. The older 175 months are unchanged.
- **Music:** Official Charts top 5 for a mid-month week.
- **Games:** ELSPA / Chart-Track "Leisure Software All Formats" top 5 from dated *Digitiser* Teletext pages at superpage58.com: page 487, sub-page 1 in January and February and sub-page 2 from March to November; page 179, sub-page 2 in December. The page filed under 14 June carries the header date 16 June.
- **Cinema:** 25thframe top 5 for the first full weekend. All 12 No. 1s match Wikipedia's weekly list. UK opening dates for *Men in Black II* and *Signs* are worked out from the weekend they first appear in the charts.
- **News:** written from opened source pages, mostly Wikipedia read from the Wikimedia dump. Names, numbers and sentences were compared with those pages by script and read by eye, and details found on no page were cut or reworded. Further source pages are linked under the story.
- **Where sources differ:** Britain's curling gold is dated 21 February. The London Miss World is dated 7 December, as its own article has it (the UK year page says 23 November). Michael Jackson's Berlin balcony is dated 20 November, from his own article.
- **For human review:** no low-confidence items. 12 wrestling stories, at least one a month: Royal Rumble (2002), No Way Out (2002), WrestleMania X8, WWF Backlash (2002), WWE, King of the Ring (2002), Vengeance (2002), SummerSlam (2002), Unforgiven (2002), No Mercy (2002), Survivor Series (2002), Armageddon (2002).

## v3.14: 2003 added (24/12/2026)
- **2003:** 144 stories, 12 spotlights and 36 charts. The older 187 months are unchanged.
- **Music:** Official Charts top 5 for a mid-month week.
- **Games:** ELSPA / Chart-Track all-formats top 5. January to March from dated *Digitiser* Teletext pages at superpage58.com; April to June from GameSpot; July from gry-online.pl; August from n-europe (gry-online.pl has the same five); September to December from Gamasutra (now gamedeveloper.com).
- **Cinema:** 25thframe top 5 for the first full weekend. All 12 No. 1s match Wikipedia's weekly list.
- **News:** written from opened source pages, mostly Wikipedia read from the Wikimedia dump. Names, numbers and claims were compared with those pages by script and read by eye, and details found on no page were cut or reworded. Further source pages are linked under the story.
- **Dates worked out:** *Kill Bill* is dated 10 October, the weekend before 25thframe shows it in its second week.
- **For human review:** no low-confidence items. 12 wrestling stories: Royal Rumble (2003), No Way Out (2003), WrestleMania XIX, Backlash (2003), WWE Judgment Day (2003), Insurrextion (2003), Vengeance (2003), SummerSlam (2003), Unforgiven (2003), No Mercy (2003), Survivor Series (2003), Armageddon (2003).

## v3.15: 2004 added (24/12/2026)
- **2004:** 139 stories, 12 spotlights and 36 charts. The older 199 months are unchanged.
- **Music:** Official Charts top 5 for a mid-month week.
- **Games:** ELSPA / Chart-Track all-formats top 5, every month from Gamasutra (now gamedeveloper.com).
- **Cinema:** 25thframe top 5 for the first full weekend. All 12 No. 1s match Wikipedia's weekly list. June's Harry Potter figure leaves out the previews.
- **News:** written from opened source pages, mostly Wikipedia read from the Wikimedia dump. Names, numbers and claims were compared with those pages by script and read by eye, and details found on no page were cut or reworded. Further source pages are linked under the story.
- **For human review:** no low-confidence items. 12 wrestling stories: Royal Rumble (2004), No Way Out (2004), WrestleMania XX, Backlash (2004), WWE Judgment Day (2004), The Great American Bash (2004), Vengeance (2004), SummerSlam (2004), Unforgiven (2004), Taboo Tuesday (2004), Survivor Series (2004), Armageddon (2004).

## v3.16: 2005 added (24/12/2026)
- **2005:** 118 stories, 12 spotlights and 36 charts. The older 211 months are unchanged.
- **Music:** Official Charts top 5 for a mid-month week.
- **Games:** ELSPA / Chart-Track all-formats top 5, every month from Gamasutra (now gamedeveloper.com).
- **Cinema:** 25thframe top 5 for the first full weekend. All 12 No. 1s match Wikipedia's weekly list.
- **News:** written from opened source pages, mostly Wikipedia read from the Wikimedia dump. Names, numbers and claims were compared with those pages by script and read by eye, and details found on no page were cut or reworded. Further source pages are linked under the story.
- **For human review:** no low-confidence items. 12 wrestling stories: Royal Rumble (2005), No Way Out (2005), WrestleMania 21, WrestleMania 21, WWE Judgment Day (2005), ECW One Night Stand (2005), The Great American Bash (2005), SummerSlam (2005), Taboo Tuesday (2005), Eddie Guerrero, Survivor Series (2005), Armageddon (2005).

## v3.17: 2006 added (24/12/2026)
- **2006:** 128 stories, 12 spotlights and 36 charts. The older 223 months are unchanged.
- **Music:** Official Charts top 5 for a mid-month week.
- **Games:** ELSPA / Chart-Track all-formats top 5, every month from Gamasutra (now gamedeveloper.com).
- **Cinema:** 25thframe top 5 for the first full weekend. All 12 No. 1s match Wikipedia's weekly list.
- **News:** written from opened source pages, mostly Wikipedia read from the Wikimedia dump. Names, numbers and claims were compared with those pages by script and read by eye, and details found on no page were cut or reworded. Further source pages are linked under the story.
- **For human review:** no low-confidence items. 14 wrestling stories: New Year's Revolution (2006), Royal Rumble (2006), No Way Out (2006), Saturday Night's Main Event, WrestleMania 22, WWE Judgment Day (2006), ECW One Night Stand (2006), The Great American Bash (2006), SummerSlam (2006), Unforgiven (2006), No Mercy (2006), Survivor Series (2006), December to Dismember (2006), Armageddon (2006).

## v3.18: 2007 added (24/12/2026)
- **2007:** 113 stories, 12 spotlights and 36 charts. The older 235 months are unchanged.
- **Music:** Official Charts top 5 for a mid-month week.
- **Games:** ELSPA / Chart-Track all-formats top 5, January to August from Gamasutra (now gamedeveloper.com), September to December from VideoGamer, because Gamasutra then switched to charts split by format. VideoGamer does not list the formats, so those are shown as "All formats".
- **Cinema:** 25thframe top 5 for the first full weekend. All 12 No. 1s match Wikipedia's weekly list.
- **News:** written from opened source pages, mostly Wikipedia read from the Wikimedia dump. Names, numbers and claims were compared with those pages by script and read by eye, and details found on no page were cut or reworded. Further source pages are linked under the story.
- **For human review:** no low-confidence items. 12 wrestling stories: Royal Rumble (2007), No Way Out (2007), WrestleMania 23, Backlash (2007), WWE Judgment Day (2007), Vengeance: Night of Champions, The Great American Bash (2007), SummerSlam (2007), Unforgiven (2007), No Mercy (2007), Survivor Series (2007), Armageddon (2007).

## v3.19: 2008 added (24/12/2026)
- **2008:** 131 stories, 12 spotlights and 36 charts. The older 247 months are unchanged.
- **Music:** Official Charts top 5 for a mid-month week.
- **Games:** ELSPA / Chart-Track all-formats top 5, every month from VideoGamer. It does not list the formats, so they are shown as "All formats".
- **Cinema:** 25thframe top 5 for the first full weekend. All 12 No. 1s match Wikipedia's weekly list.
- **News:** written from opened source pages, mostly Wikipedia read from the Wikimedia dump. Names, numbers and claims were compared with those pages by script and read by eye, and details found on no page were cut or reworded. Further source pages are linked under the story.
- **For human review:** no low-confidence items. 13 wrestling stories: Royal Rumble (2008), No Way Out (2008), WrestleMania XXIV, Backlash (2008), WWE Judgment Day (2008), Night of Champions (2008), The Great American Bash (2008), SummerSlam (2008), Unforgiven (2008), No Mercy (2008), Cyber Sunday (2008), Survivor Series (2008), Armageddon (2008).

## v3.20: 2009 added (24/12/2026)
- **2009:** 134 stories, 12 spotlights and 36 charts. The older 259 months are unchanged.
- **Music:** Official Charts top 5 for a mid-month week.
- **Games:** ELSPA / Chart-Track all-formats top 5, every month from VideoGamer. It does not list the formats, so they are shown as "All formats".
- **Cinema:** 25thframe top 5 for the first full weekend. All 12 No. 1s match Wikipedia's weekly list.
- **News:** written from opened source pages, mostly Wikipedia read from the Wikimedia dump. Names, numbers and claims were compared with those pages by script and read by eye, and details found on no page were cut or reworded. Further source pages are linked under the story.
- **For human review:** no low-confidence items. 15 wrestling stories: Royal Rumble (2009), No Way Out (2009), Test (wrestler), WrestleMania 25, WWE Judgment Day (2009), Extreme Rules (2009), Mitsuharu Misawa, Night of Champions (2009), SummerSlam (2009), Breaking Point (2009), Hell in a Cell (2009), Lou Albano, Survivor Series (2009), Umaga (wrestler), TLC: Tables, Ladders & Chairs (2009).

## v3.21: 2010 added (24/12/2026)
- **2010:** 135 stories, 12 spotlights and 36 charts. The older 271 months are unchanged.
- **Music:** Official Charts top 5 for a mid-month week.
- **Games:** ELSPA / Chart-Track all-formats top 5: VideoGamer for January, February, May, June and December, Gamasutra for March, April and July to November. VideoGamer does not list the formats, so its games are shown as "All formats".
- **Cinema:** 25thframe top 5 for the first full weekend. All 12 No. 1s match Wikipedia's weekly list.
- **News:** written from opened source pages, mostly Wikipedia read from the Wikimedia dump. Names, numbers and claims were compared with those pages by script and read by eye, and details found on no page were cut or reworded. Further source pages are linked under the story.
- **For human review:** no low-confidence items. 15 wrestling stories: Royal Rumble (2010), Jack Brisco, Elimination Chamber (2010), WrestleMania XXVI, Chris Kanyon, Extreme Rules (2010), Over the Limit (2010), The Nexus (professional wrestling), Money in the Bank (2010), Lance Cade, SummerSlam (2010), Night of Champions (2010), Hell in a Cell (2010), Survivor Series (2010), TLC: Tables, Ladders & Chairs (2010).

## v3.22: January to May 1987 added (24/12/2026)
- **1987:** 59 stories, 5 spotlights and 15 charts for January to May, so the year is now complete. The other 283 months are unchanged.
- **Music:** Official Charts top 5 for a mid-month week.
- **Games:** Gallup computer top 5 from computerhits.org, as printed in Commodore User (January) and Popular Computing Weekly (February to May).
- **Cinema:** 25thframe top 5 (approximate figures). The weekends of 2–4 and 9–11 January and 1–3 May disagree with Wikipedia's weekly No. 1s, so 16–18 January and 8–10 May are used instead. All five No. 1s shown match.
- **News:** written from opened source pages, mostly Wikipedia read from the Wikimedia dump. Names, numbers and claims were compared with those pages by script and read by eye, and details found on no page were cut or reworded. Further source pages are linked under the story.
- **For human review:** no low-confidence items. 5 wrestling stories: Hart Foundation, Randy Savage, WrestleMania III, Crockett Cup, SuperClash II.

## v3.23: all of 1986 added (24/12/2026)
- **1986:** 132 stories, 12 spotlights and 35 charts. The other 288 months are unchanged.
- **Music:** Official Charts top 5 for a mid-month week.
- **Games:** Gallup computer top 5 from computerhits.org, as printed in Commodore User. Most are for the month to the date shown. No chart for November was found, so that month has none rather than a guess.
- **Cinema:** 25thframe top 5 (approximate figures). The weekends of 11–13 April, 1–3 August and 5–7 September disagree with Wikipedia's weekly No. 1s, so 18–20 April, 15–17 August and 12–14 September are used instead. All 12 No. 1s shown match.
- **News:** written from opened source pages, mostly Wikipedia read from the Wikimedia dump. Names, numbers and claims were compared with those pages by script and read by eye, and details found on no page were cut or reworded. Further source pages are linked under the story.
- **For human review:** no low-confidence items. 11 wrestling stories: Tito Santana, King Kong Bundy, WrestleMania 2, Saturday Night's Main Event, Stan Hansen, The Great American Bash (1986), Paul Orndorff, Saturday Night's Main Event, Magnum T. A., Starrcade '86: The Skywalkers, Saturday Night's Main Event.

## v3.24: all of 1985 added (24/12/2026)
- **1985:** 128 stories, 12 spotlights and 36 charts. The other 300 months are unchanged.
- **Music:** Official Charts top 5 for a mid-month week.
- **Games:** computerhits.org, which transcribes the charts printed in magazines of the time. Mostly Gallup all-formats charts from Commodore User. Where no all-formats chart was found the month has a chart for one kind of computer, and the label says so: February is BBC Micro and Electron, April is Amstrad. December's is the month to about 5 January 1986, the same chart as January 1986.
- **Cinema:** 25thframe top 5 (approximate figures). The weekends of 15–17 March, 12–14 April, 12–14 July and 16–18 August disagree with Wikipedia's weekly No. 1s, so 22–24 March, 19–21 April, 5–7 July and 2–4 August are used instead. All 12 No. 1s shown match.
- **News:** written from opened source pages, mostly Wikipedia read from the Wikimedia dump. Names, numbers and claims were compared with those pages by script and read by eye, and details found on no page were cut or reworded. Further source pages are linked under the story.
- **For human review:** no low-confidence items. 13 wrestling stories: Paul Luty, The War to Settle the Score, WrestleMania I, 1985 in professional wrestling, Saturday Night's Main Event, 1985 in professional wrestling, The Great American Bash, 1985 in professional wrestling, World of Sport (British TV programme), Saturday Night's Main Event, The Wrestling Classic, Starrcade (1985), Terry Funk.

## v3.25: all of 1984 added (24/12/2026)
- **1984:** 129 stories, 12 spotlights and 36 charts. The other 312 months are unchanged.
- **Music:** Official Charts top 5 for a mid-month week.
- **Games:** computerhits.org, which transcribes the charts printed in magazines of the time: NOP charts from Computer & Video Games, and MRIB charts from Big K for January, March and September. No all-formats chart was found for February, so that month has a BBC Micro and Electron chart, and the label says so.
- **Cinema:** 25thframe top 5 (approximate figures). Not compared with a second source for this year.
- **News:** written from opened source pages, mostly Wikipedia read from the Wikimedia dump. Names, numbers and claims were compared with those pages by script and read by eye, and details found on no page were cut or reworded. Further source pages are linked under the story.
- **For human review:** no low-confidence items. 12 wrestling stories: Hulk Hogan, El Santo, Jushin Liger, Pirata Morgan, Kerry Von Erich, Hulk Hogan, Black Saturday (professional wrestling), The Brawl to End It All, Greg Valentine, Shawn Michaels, Starrcade '84: The Million Dollar Challenge, David Schultz (professional wrestler).


## v3.26: all of 1983 added (24/12/2026)
- **1983:** 129 stories, 12 spotlights and 27 charts. The other 324 months are unchanged.
- **Music:** Official Charts top 5 for a mid-month week (May uses the week of 8 May, because the next page could not be read).
- **Games:** no UK games chart was found for January to September, so those months have none. October to December use the BBC Micro and Electron charts printed in Acorn User, transcribed at computerhits.org, and the labels say so.
- **Cinema:** 25thframe top 5 (approximate figures). Not compared with a second source for this year.
- **News:** written from opened source pages, mostly Wikipedia read from the Wikimedia dump. Names, numbers and claims were compared with those pages by script and read by eye, and details found on no page were cut or reworded. Further source pages are linked under the story.
- **For human review:** no low-confidence items. 11 wrestling stories: Don Muraco, 1983 in professional wrestling, AWA Super Sunday, Jerry Lawler, Hulk Hogan, Kerry Von Erich, Satoru Sayama, EMLL 50th Anniversary Show, Jimmy Snuka, Starrcade (1983), The Iron Sheik.


## v3.27: all of 1982 added (24/12/2026)
- **1982:** 133 stories, 12 spotlights and 24 charts. The other 336 months are unchanged.
- **Music:** Official Charts top 5 for a mid-month week.
- **Games:** no UK games chart was found for any month of 1982, so there are none.
- **Cinema:** 25thframe (approximate figures; not compared with a second source). The site lists fewer than five films for January, February, May, June and August, so those charts are shorter. It also lists The Draughtsman's Contract in January and February 1982, before the film was released, so that entry was left out as an error.
- **News:** written from opened source pages, mostly Wikipedia read from the Wikimedia dump. Names, numbers and claims were compared with those pages by script and read by eye, and details found on no page were cut or reworded. Further source pages are linked under the story.
- **For human review:** no low-confidence items. 12 wrestling stories: Jimmy Snuka, 1982 in professional wrestling, 1982 in professional wrestling, Andy Kaufman, Mark Rocco, Jimmy Snuka, 1982 in professional wrestling, Dynamite Kid, Jack Veneno, Nick Bockwinkel, Andy Kaufman, Kerry Von Erich.


## v3.28: all of 1981 added (24/12/2026)
- **1981:** 141 stories, 12 spotlights and 24 charts. The other 348 months are unchanged.
- **Music:** Official Charts top 5 for a mid-month week.
- **Games:** no UK games chart was found for any month of 1981, so there are none.
- **Cinema:** 25thframe (approximate figures; not compared with a second source). The site lists fewer than five films for January, February, June and December, so those charts are shorter.
- **News:** written from opened source pages, mostly Wikipedia read from the Wikimedia dump. Names, numbers and claims were compared with those pages by script and read by eye, and details found on no page were cut or reworded. Further source pages are linked under the story.
- **For human review:** no low-confidence items. 14 wrestling stories: Ric Flair, 1981 in professional wrestling, Pedro Morales, Satoru Sayama, Tommy Rich, André the Giant, Don Muraco, André the Giant, Hulk Hogan, Ric Flair, Shirley Crabtree, Killer Khan, Pedro Morales, World Tag League (NJPW).


## v3.29: all of 1980 added (24/12/2026)
- **1980:** 117 stories, 12 spotlights and 24 charts. The other 360 months are unchanged.
- **Music:** Official Charts top 5 for a mid-month week.
- **Games:** no UK games chart was found for any month of 1980, so there are none.
- **Cinema:** 25thframe (approximate figures; not compared with a second source). The site lists fewer than five films for July, August and December, so those charts are shorter.
- **News:** written from opened source pages, mostly Wikipedia read from the Wikimedia dump. Names, numbers and claims were compared with those pages by script and read by eye, and details found on no page were cut or reworded. Further source pages are linked under the story.
- **For human review:** no low-confidence items. 7 wrestling stories: Larry Zbyszko, Ken Patera, Verne Gagne, Bruno Sammartino, Hercules (bear), Rick Martel, Pedro Morales.


## v3.30: all of 1979 added (24/12/2026)
- **1979:** 125 stories, 12 spotlights and 24 charts. The other 372 months are unchanged.
- **Music:** Official Charts top 5 for a mid-month week.
- **Games:** no UK games chart was found for any month of 1979, so there are none.
- **Cinema:** 25thframe (approximate figures; not compared with a second source). The site lists fewer than five films for May, June, July and August, so those charts are shorter.
- **News:** written from opened source pages, mostly Wikipedia read from the Wikimedia dump. Names, numbers and claims were compared with those pages by script and read by eye, and details found on no page were cut or reworded. Further source pages are linked under the story.
- **For human review:** no low-confidence items. 9 wrestling stories: Harley Race, The Valiant Brothers, Verne Gagne, Ric Flair, Dusty Rhodes (wrestler), Jimmy Snuka, Tito Santana, Giant Baba, Bob Backlund.

## v3.31: 1980 rewritten (24/12/2026)
- **Why:** the 1980 texts were vague and chatty compared with the other years. All of its stories and spotlights now name people, dates and results, in the house style.
- **Unchanged:** the choice of stories, their dates, sources and videos, all charts, and the other 372 months.
- **Checks:** new details were looked up on the linked pages; those not found there were cut or reworded.

## v3.32: 1981 rewritten (24/12/2026)
- **Why:** the 1981 texts were vague and chatty compared with the other years. All of its stories and spotlights now name people, dates and results, in the house style.
- **Unchanged:** the choice of stories, their dates, sources and videos, all charts, and the other 372 months.
- **Checks:** new details were looked up on the linked pages; those not found there were cut or reworded.

## v3.33: 1982 rewritten (24/12/2026)
- **Why:** the 1982 texts were vague and chatty compared with the other years. All of its stories and spotlights now name people, dates and results, in the house style.
- **Unchanged:** the choice of stories, their dates, sources and videos, all charts, and the other 372 months.
- **Checks:** new details were looked up on the linked pages; those not found there were cut or reworded.


## v3.34: all of 1978 added (24/12/2026)
- **1978:** 137 stories, 12 spotlights and 24 charts. The other 384 months are unchanged.
- **Music:** Official Charts top 5 for a mid-month week.
- **Games:** no UK games chart was found for any month of 1978, so there are none.
- **Cinema:** 25thframe (approximate figures; not compared with a second source). The site lists fewer than five films for January, February, March, June, July, August and October, so those charts are shorter.
- **News:** written from opened source pages, mostly Wikipedia read from the Wikimedia dump. Names, numbers and claims were compared with those pages by script and read by eye, and details found on no page were cut or reworded. Further source pages are linked under the story.
- **For human review:** no low-confidence items. 9 wrestling stories: Harley Race, Bob Backlund, 1978 in professional wrestling, 1978 in professional wrestling, Lonnie Mayne, Sangre Chicana, 1978 in professional wrestling, 1978 in professional wrestling, 1978 in professional wrestling.


## v3.35: all of 1977 added (24/12/2026)
- **1977:** 113 stories, 12 spotlights and 24 charts. The other 396 months are unchanged.
- **Music:** Official Charts top 5 for a mid-month week.
- **Games:** no UK games chart was found for any month of 1977, so there are none.
- **Cinema:** 25thframe (approximate figures; not compared with a second source). The site lists fewer than five films for February to June, November and December (only one for June and December), so those charts are shorter.
- **News:** written from opened source pages, mostly Wikipedia read from the Wikimedia dump. Names, numbers and claims were compared with those pages by script and read by eye, and details found on no page were cut or reworded. Further source pages are linked under the story.
- **For human review:** no low-confidence items. 8 wrestling stories: Harley Race, 1977 in professional wrestling, Seiji Sakaguchi, 1977 in professional wrestling, Hulk Hogan, Fishman (wrestler), 1977 in professional wrestling, Great Antonio.


## v3.36: all of 1976 added (24/12/2026)
- **1976:** 115 stories, 12 spotlights and 24 charts. The other 408 months are unchanged.
- **Music:** Official Charts top 5 for a mid-month week.
- **Games:** no UK games chart was found for any month of 1976, so there are none.
- **Cinema:** 25thframe (approximate figures; not compared with a second source). The site lists fewer than five films for every month but January (only one for August and December), so those charts are shorter.
- **News:** written from opened source pages, mostly Wikipedia read from the Wikimedia dump. Names, numbers and claims were compared with those pages by script and read by eye, and details found on no page were cut or reworded. Further source pages are linked under the story.
- **For human review:** no low-confidence items. 11 wrestling stories: Fishman (wrestler), Muhammad Ali vs. Antonio Inoki, Bruno Sammartino, Executioners (professional wrestling), Muhammad Ali vs. Antonio Inoki, Valiant Brothers, Jack Brisco, EMLL 43rd Anniversary Show, El Faraón, Marty Jones, Chief Jay Strongbow.


## v3.37: all of 1975 added (24/12/2026)
- **1975:** 120 stories, 12 spotlights and 24 charts. The other 420 months are unchanged.
- **Music:** Official Charts top 5 for a mid-month week.
- **Games:** no UK games chart was found for any month of 1975, so there are none.
- **Cinema:** 25thframe (approximate figures; not compared with a second source). The site lists fewer than five films for every month but January (only one for November), so those charts are shorter.
- **News:** written from opened source pages, mostly Wikipedia read from the Wikimedia dump. Names, numbers and claims were compared with those pages by script and read by eye, and details found on no page were cut or reworded. Further source pages are linked under the story.
- **For human review:** no low-confidence items. 15 wrestling stories: Bobby Heenan, Universal Wrestling Association, Gary Hart (wrestler), Pedro Morales, G1 Climax, Valiant Brothers, Wahoo McDaniel, Johnny Valentine, Lonnie Mayne, Jim Londos, Ric Flair, Johnny Valentine, Nick Bockwinkel, Terry Funk, Villano III.


## v3.38: all of 1974 added (24/12/2026)
- **1974:** 108 stories, 12 spotlights and 24 charts. The other 432 months are unchanged.
- **Music:** Official Charts top 5 for a mid-month week.
- **Games:** no UK games chart was found for any month of 1974, so there are none.
- **Cinema:** 25thframe (approximate figures; not compared with a second source). The site lists fewer than five films for May to November (only one for November), so those charts are shorter.
- **News:** written from opened source pages, mostly Wikipedia read from the Wikimedia dump. Names, numbers and claims were compared with those pages by script and read by eye, and details found on no page were cut or reworded. Further source pages are linked under the story.
- **For human review:** no low-confidence items. 13 wrestling stories: Valiant Brothers, Abdullah the Butcher, G1 Climax, Valiant Brothers, Ric Flair, Don Muraco, Jerry Lawler, World of Sport (British TV programme), Dr. Wagner, Billy Robinson, Dino Bravo, Giant Baba, Fishman (wrestler).


## v3.39: all of 1973 added (24/12/2026)
- **1973:** 114 stories, 12 spotlights and 13 charts. The other 444 months are unchanged.
- **Music:** Official Charts top 5 for a mid-month week.
- **Games:** no UK games chart was found for any month of 1973, so there are none.
- **Cinema:** 25thframe (approximate figures; not compared with a second source) for December only, where it lists two films. It has nothing before December 1973. Wikipedia's old list of 1970s UK number-one films was withdrawn there as unreliable, so it was not used.
- **News:** written from opened source pages, mostly Wikipedia read from the Wikimedia dump. Names, numbers and claims were compared with those pages by script and read by eye, and details found on no page were cut or reworded. Further source pages are linked under the story.
- **For human review:** no low-confidence items. 12 wrestling stories: Johnny Valentine, Johnny Valentine, André the Giant, El Faraón, Harley Race, Dory Funk, Jack Brisco, World Wrestling Council, Fishman (wrestler), Jimmy Snuka, Stan Stasiak, Bruno Sammartino.


## v3.40: all of 1972 added (24/12/2026)
- **1972:** 118 stories, 12 spotlights and 12 charts. The other 456 months are unchanged.
- **Music:** Official Charts top 5 for a mid-month week.
- **Games:** no UK games chart was found for any month of 1972, so there are none.
- **Cinema:** none. The source used for later years, 25thframe, has nothing before December 1973, and Wikipedia's old list of 1970s UK number-one films was withdrawn there as unreliable.
- **News:** written from opened source pages, mostly Wikipedia read from the Wikimedia dump. Names, numbers and claims were compared with those pages by script and read by eye, and details found on no page were cut or reworded. Further source pages are linked under the story.
- **For human review:** no low-confidence items. 12 wrestling stories: New Japan Pro-Wrestling, Nick Bockwinkel, New Japan Pro-Wrestling, Ray Mendoza, Chief Jay Strongbow, Dory Funk Jr., The Fabulous Moolah, Dino Bravo, Pedro Morales, All Japan Pro Wrestling, Gino Brito, Ric Flair.


## v3.41: all of 1971 added (24/12/2026)
- **1971:** 115 stories, 12 spotlights and 12 charts. The other 468 months are unchanged.
- **Music:** Official Charts top 5 for a mid-month week.
- **Games:** no UK games chart was found for any month of 1971, so there are none.
- **Cinema:** none. The source used for later years, 25thframe, has nothing before December 1973, and Wikipedia's old list of 1970s UK number-one films was withdrawn there as unreliable.
- **News:** written from opened source pages, mostly Wikipedia read from the Wikimedia dump. Names, numbers and claims were compared with those pages by script and read by eye, and details found on no page were cut or reworded. Further source pages are linked under the story.
- **For human review:** no low-confidence items. 13 wrestling stories: Dory Funk Jr., Ivan Koloff, Pedro Morales, Antonio Inoki, NWA Americas Heavyweight Championship, Red Bastien, World Tag Team Championship (WWE, 1971–2010), Hercules Cortez, Freddie Blassie, EMLL 38th Anniversary Show, WWA World Heavyweight Championship (Indianapolis), WWF International Tag Team Championship, Karl Gotch.


## v3.42: all of 1970 added (24/12/2026)
- **1970:** 114 stories, 12 spotlights and 12 charts. The other 480 months are unchanged.
- **Music:** Official Charts top 5 for a mid-month week.
- **Games:** no UK games chart was found for any month of 1970, so there are none.
- **Cinema:** none. The source used for later years, 25thframe, has nothing before December 1973, and Wikipedia's old list of 1970s UK number-one films was withdrawn there as unreliable.
- **News:** written from opened source pages, mostly Wikipedia read from the Wikimedia dump. Names, numbers and claims were compared with those pages by script and read by eye, and details found on no page were cut or reworded. Further source pages are linked under the story.
- **For human review:** no low-confidence items. 12 wrestling stories: Strong Kobayashi, Jack Brisco, Ray Mendoza, Tony Parisi (wrestler), Geeto Mongol, Johnny Barend, Pedro Morales, EMLL 37th Anniversary Show, Rusher Kimura, Bobo Brazil, Pedro Morales, Juicio Final (1970).

## v3.43: British touch, trial on two months (30/12/2026)
- **October 1980:** added Hattie Jacques and *The Amazing Adventures of Morph*.
- **January 1997:** added Channel 4's last closedown and *Brass Eye*.
- Existing stories, charts and spotlights are unchanged, and so are the other 490 months.
- **Sources:** Wikipedia pages opened on 30/12/2026, linked under each story.

## v3.44: British stories for the thin months (30/12/2026)
- **72 stories added to 51 months** between July 1987 and December 1998 that had two British stories or fewer. Existing stories, charts and spotlights are unchanged.
- **Sources:** mostly Wikipedia read from the Wikimedia dump; names and numbers were compared with those pages by script. Further source pages are linked under each story.
- The months from 2004 to 2010 that the first count flagged already had three or more British stories, so they were left alone.

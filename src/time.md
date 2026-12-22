# Simulatietijd en timers

Geef in `Game::update` de ontvangen `dt` in seconden door aan je klok. Bepaal per systeem welke tijd het gebruikt. Een menu kan blijven reageren terwijl de wereld stilstaat. Bewaar klokken en timers als velden van je game of scène, zodat ze tussen frames hun voortgang behouden.

## Pauzeren en versnellen

```rust
use veyra::{SimClock, Stopwatch};

let mut wereld = SimClock::new();
let mut menu = Stopwatch::new();
wereld.set_speed(2.0);

for frame in 0..3 {
    let dt = 0.05;
    if frame == 1 { wereld.pause(); }
    if frame == 2 { wereld.resume(); }

    wereld.update(dt);
    menu.tick(dt);
    let game_dt = wereld.delta();
    assert_eq!(game_dt, if frame == 1 { 0.0 } else { 0.1 });
}

assert!((wereld.elapsed() - 0.20).abs() < 0.00001);
assert_eq!(wereld.unscaled_elapsed(), menu.elapsed());
```

Met `set_speed` kies je bijvoorbeeld 0,5×, 1×, 2× of 4×. Nul pauzeert de klok. `resume()` herstelt de laatste positieve snelheid. Een positieve snelheid instellen hervat de klok ook. `reset()` wist beide tellers en de laatste delta, met behoud van snelheid en pauzestand. Negatieve en niet-eindige snelheden worden genegeerd. Ongeldige tijdstappen tellen als nul.

Gebruik `TimeScale` als je alleen een tijdstap wilt schalen. Voor een meting met de monotone systeemklok gebruik je `RealClock`. Veyra begrenst de frametijd op 0,1 seconde, dus ook `unscaled_elapsed()` telt bij lange frames minder tijd dan werkelijk verstreken is.

```rust
use veyra::{RealClock, TimeScale};

let vertraging = TimeScale::new(0.5);
assert_eq!(vertraging.scale(0.1), 0.05);

let mut klok = RealClock::new();
let sinds_vorige_tick = klok.tick();
let sinds_start = klok.elapsed();
assert!(sinds_vorige_tick >= 0.0 && sinds_start >= 0.0);
```

## Timers en wachttijden

`Timer::tick` geeft het aantal verstreken intervallen terug. Bij een herhaling blijft de resttijd bewaard. Een eenmalige timer meldt de afloop precies één keer. Een `Cooldown` is meteen beschikbaar en begint pas te lopen na een geslaagde `try_trigger()`. In Poortwachter bepaalt dit hoe snel de speler opnieuw kan schieten.

```rust
use veyra::{Cooldown, Timer};

let mut interval = Timer::repeating(0.5);
let mut melding = Timer::once(1.0);
let mut actie = Cooldown::new(0.25);

assert!(actie.try_trigger());
assert!(!actie.try_trigger());
let game_dt = 1.25;
actie.update(game_dt);
assert!(actie.is_ready());
assert_eq!(interval.tick(game_dt), 2);
assert_eq!(interval.remaining(), 0.25);
assert_eq!(melding.tick(game_dt), 1);
assert_eq!(melding.tick(game_dt), 0);
```

Bij `Timer` en `Stopwatch` behoudt `reset()` de pauzestand en hervat `restart()` de telling vanaf nul. Bij `Cooldown` maakt `reset()` de actie meteen beschikbaar. Een duur van nul, een negatieve duur of een niet-eindige duur schakelt herhaling uit. Een eenmalige timer is dan al afgelopen en een cooldown is direct beschikbaar. Pauzeer ook de verwerking van spelacties als je tijdens pauze geen nieuwe acties wilt toestaan.

## Vaste simulatiestappen

Geef de geschaalde tijd aan `FixedStep` en gebruik binnen de lus steeds dezelfde stapduur.

```rust
use veyra::FixedStep;

let mut stappen = FixedStep::from_hz(60).unwrap();
let mut positie = 0.0;
for _ in 0..stappen.tick(1.0 / 30.0) {
    positie += 120.0 * stappen.step_seconds();
}
assert!((positie - 4.0).abs() < 0.0001);
```

`FixedStep::new(0.02)` kiest een stap van 20 milliseconden. De duur moet positief en eindig zijn. Standaard voert de lus maximaal acht stappen per update uit. Met `with_max_steps(16)` verhoog je die grens. Overtollige hele stappen vervallen om lange inhaallussen te voorkomen. `dropped_steps()` telt ze sinds de laatste reset. De resterende fractie is via `alpha()` beschikbaar voor interpolatie tussen de vorige en huidige positie.

## Kalender en dagelijkse gebeurtenissen

`GameTime::new(120.0)` maakt een kalender met 24 uur van 60 minuten per dag. Eén dag duurt dan 120 simulatieseconden. De telling begint op dag 1 om 00:00. Met `with_calendar(120.0, 10, 50)` kies je tien uur van vijftig minuten. Alle drie de waarden moeten positief en eindig zijn.

```rust
use veyra::GameTime;

let mut tijd = GameTime::new(120.0).unwrap();
tijd.set_time(1, 23, 30).unwrap();
let gebeurtenissen = tijd.update(152.5);
assert_eq!((tijd.day(), tijd.hour(), tijd.minute()), (3, 6, 0));
assert_eq!(gebeurtenissen.days(), 2);
assert_eq!(gebeurtenissen.at(6, 0), 2);
assert_eq!(tijd.day_fraction(), 0.25);
```

`TimeEvents` telt de gepasseerde minuut-, uur- en daggrenzen met `minutes()`, `hours()` en `days()`. Het begintijdstip telt niet mee, het eindtijdstip wel. Zo verlies je geen gebeurtenissen bij versnellen en krijg je geen dubbele melding bij pauze. Een ongeldig tijdstip bij `at` levert nul op. Met `set_time` verplaats je de klok zonder gebeurtenissen te activeren. Een ongeldige invoer geeft een fout en laat de tijd ongewijzigd.

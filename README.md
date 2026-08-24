# FM-Transmitter-
A simple FM Transmitter wit Pi Pico and old cables.
Playing FM transmitter on various Microcontrollers without using any external hardware

ALERT !!!
Do not use near public place , don't attach long wires(50cm - 75cm) in the GPIO 21 , it will act as an antenna and be more powerful and  transmit long distances,
which could easily be illegal in Germany(Europe)<br>
DO IT FOR EXPERIMENTAL PURPOSES!!!!!<br>

Easy Instructions:<br>
1.Just press Boot pin on your Raspberry Pi Pico then plug it to your computer via usb cable you will see a new drive<br>
2.now either copy/paste or drag and drop one of the .uf2 files<br>
3. Then get a radio and set the Frequency to the number as in the file name<br>
4. Now you can play music on your laptop with the Pico attach and your hear the music on your radio<br>
If its your first time with the Pico get started here --> <a href="https://projecthub.arduino.cc/angadiameya007/getting-started-with-raspberry-pi-pico-in-arduino-ide-5e13ee">Getting Started with Raspberry Pi Pico in Arduino IDE</a><br> 

good luck and fun!




if os.path.isfile(MANUAL_SELL_FLAG):
    os.remove(MANUAL_SELL_FLAG)
    if position_open:
        log.info("🟡 Manueller Verkauf.")
        order = place_order(
            exchange, "sell", SYMBOL, base_free, last_price, reason="manual"
        )
        if order:
            fill               = order.get("average") or last_price
            pnl                = (fill - entry_price) / entry_price * 100
            position_open      = False
            entry_price        = None
            peak_price         = None
            cooldown_remaining = COOLDOWN_CANDLES  # ← NEU! Cooldown starten
            log.info(f"Cooldown nach manuellem Verkauf: {COOLDOWN_CANDLES} Kerzen")
            send_telegram(
                f"🟡 Manuell verkauft: {SYMBOL} @ {fill:.2f} | "
                f"PnL: {pnl:.2f}% | Cooldown: {COOLDOWN_CANDLES} Kerzen"
            )
            recent_trades.append({
                "time":    pd.Timestamp.now(tz="UTC").isoformat(),
                "side":    "sell",
                "price":   fill,
                "amount":  base_free,
                "reason":  "manual",
                "pnl_pct": round(pnl, 3),
            })
    else:
        log.warning("Manueller Verkauf: keine Position offen.")

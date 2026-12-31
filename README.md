# Orbit Island

A switchable desktop island for the Windows **Smooth add-ons build**. Hover to expand, scroll through cards, then click the center to keep a card open. Click the center again to collapse it. Click a dot on the right or swipe to switch cards.

![Clock and current week](clock.png)

![Media controls](music.png)

![CPU and memory](system.png)

## Compatibility

Requires a Smooth build with **Settings → Add-ons**, support for the `island` array and embedded `i18n` tables. Stock Smooth 0.7.1 and the earlier single-card add-ons prototype cannot load Orbit. This repository distributes the add-on only. The previews use sample data.

## Install

1. Open **Settings → Add-ons** and paste `https://github.com/damian5602/smooth-orbit` into the GitHub field.
2. Select **Next**, check the repository and version, and select **Install**.
3. Enable **Orbit Island**. It owns the notch while enabled. Disabling Orbit restores the previous notch setting. The Pill can stay disabled.

For manual installation, download `orbit.toml` and `orbit.toml.sha256` from the [latest release](https://github.com/damian5602/smooth-orbit/releases/latest). Copy both into the folder opened by **Add-ons → Open folder**. Do not install two island layouts at the same time. To update an enabled copy, select **Refresh** and confirm the new version.

## Cards and settings

- The compact view prioritizes an unfinished transfer from another enabled add-on, then active playback, then the clock. Select **Manual** to keep your chosen card.
- The clock shows the current week. The media card uses Windows playback controls. The agenda shows the next or current event today.
- Weather uses Smooth's configured weather source. The battery card appears on supported hardware. The network card shows throughput, which is independent of per-file progress.
- Choose hover or click, floating or attached, and hide the agenda, meters or other add-ons. Select **Smooth** for the host theme or **Lagoon** for the custom palette. Windows contrast themes always take priority. Smooth handles accessibility and collisions.
- English is the default. Polish names, descriptions and settings are embedded. Card labels use Smooth's language packs.

Orbit is a declarative manifest. All drawing and data access happen in the host. This add-on ships no executables and requests no credentials.

## Instalacja po polsku

Wymagana jest wersja Smooth z obsługą układów wyspy i tłumaczeń dodatków. W **Ustawienia → Dodatki** wklej adres tego repozytorium, wybierz **Dalej**, **Zainstaluj** i włącz **Wyspę Orbit**. Najedź na wyspę, przewijaj karty kółkiem i kliknij środek, aby przypiąć widok. Drugi klik zwija wyspę. Klikaj kropki po prawej, aby przejść do konkretnej karty. W ustawieniach wyglądu wybierz Smooth lub Lagoon. Przełącznik Pill może pozostać wyłączony.

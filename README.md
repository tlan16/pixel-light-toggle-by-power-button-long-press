# Pixel 8: hold Power to toggle the torch without Zygisk

On the rooted Pixel 8 (`shiba`), we confirmed that holding the physical Power button for 600 ms toggles the torch once, before release. A short tap does not toggle the torch. SukiSU grants root to the shell listener; [PixelLight](https://github.com/chenxiaolong/PixelLight) controls the light without a root grant. No Zygisk, LSPosed, Shizuku, or boot module is involved.

## Setup

1. Install PixelLight, open it once, grant camera permission, and check that it can turn the torch on and off.
2. From the computer, run `adb shell`, then `su`. Run the remaining commands at the phone’s root prompt (`shiba:/ #`).
3. Run `settings get global power_button_long_press` and note the original value. On this Pixel it was `5` (Assistant). Run `settings put global power_button_long_press 0` and confirm that holding Power no longer opens Assistant. This is separate from the listener: reading input events does not consume them. [Android power-button behavior definitions](https://android.googlesource.com/platform/frameworks/base/+/master/services/core/java/com/android/server/policy/PhoneWindowManager.java)
4. Test PixelLight independently: run `am start --user current -n com.chiller3.pixellight/.ToggleActivity` twice. One call should turn the light on; the next should turn it off.

## Working listener

The first prototype measured the interval between `KEY_POWER` down and up: short taps measured 175 and 233 ms, and holds measured 933 and 1091 ms. That distinguished the gestures but acted too late. The working version starts a timer on key-down and cancels it on early release. Each press gets a unique marker so a second press cannot reactivate the first press’s timer. The input source is Android’s [`getevent`](https://source.android.com/docs/core/interaction/input/getevent).

Paste the whole block into the root shell:

```sh
(
  d=$(mktemp -d /data/local/tmp/torch-hold.XXXXXX) || exit 1
  trap 'rm -rf "$d"' EXIT
  trap 'exit 130' INT TERM

  getevent -lt | (
    n=0
    held=
    while read -r line; do
      case "$line" in
        *EV_KEY*KEY_POWER*DOWN)
          [ -z "$held" ] || continue
          n=$((n + 1))
          held="$d/$n"
          : > "$held" || exit 1

          (
            sleep 0.6
            [ -f "$held" ] || exit 0
            echo "600 ms reached: toggling torch"
            am start --user current -n com.chiller3.pixellight/.ToggleActivity
          ) &
          ;;
        *EV_KEY*KEY_POWER*UP)
          [ -z "$held" ] || rm -f "$held"
          held=
          ;;
      esac
    done
  )
)
```

## Verify and roll back

With the phone unlocked, try a short tap, then hold Power for two seconds. The torch should toggle while the button is still down, not again on release. A second hold should turn it off. Repeat starting locked with the display dark; note whether the screen wakes as a separate behavior.

`Ctrl+C` stops the listener. It does not start again at boot, and stopping it does not restore the Assistant gesture. To return this Pixel to its original configuration, turn the torch off if needed, stop the listener, and run:

```sh
settings put global power_button_long_press 5
```


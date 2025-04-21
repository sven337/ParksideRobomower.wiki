From get_pressed_key()

| Button Name | GPIO Port/Pin | Register & Bit | Hex Mask | Key Value (Inverted) | Description |
|-------------|---------------|----------------|----------|---------------------|-------------|
| "ok" | GPIOG.3 | GPIOG.ISTAT bit 3 | 0x08 | 0x01 | Confirmation button |
| "down" | GPIOG.4 | GPIOG.ISTAT bit 4 | 0x10 | 0x02 | Navigation down button |
| "up" | GPIOG.5 | GPIOG.ISTAT bit 5 | 0x20 | 0x04 | Navigation up button |
| "back" | GPIOG.6 | GPIOG.ISTAT bit 6 | 0x40 | 0x08 | Return/Cancel button |
| "home" | GPIOG.7 | GPIOG.ISTAT bit 7 | 0x80 | 0x10 | Home screen button |
| "start" | GPIOE.12 | GPIOE.ISTAT bit 12 | 0x1000 | 0x20 | Start operation button |
| "comb2" | |  |  | | Combination: start + up + down buttons |
| "comb" | |  | |  | Combination: start + home + back + ok buttons |

```C
// Key type enumeration
typedef enum {
    KEY_NONE = 0,
    KEY_OK,
    KEY_DOWN,
    KEY_UP,
    KEY_BACK,
    KEY_HOME,
    KEY_START,
    KEY_COMB,      // Combination: start + home + back + ok
    KEY_COMB2,     // Combination: start + up + down
    KEY_OTHER
} KeyType;

// Pin definitions
#define KEY_OK_PIN     (1 << 3)    // GPIOG.3
#define KEY_DOWN_PIN   (1 << 4)    // GPIOG.4
#define KEY_UP_PIN     (1 << 5)    // GPIOG.5
#define KEY_BACK_PIN   (1 << 6)    // GPIOG.6
#define KEY_HOME_PIN   (1 << 7)    // GPIOG.7
#define KEY_START_PIN  (1 << 12)   // GPIOE.12

// Button bit patterns (after inverting GPIO readings - active high logic)
#define BTN_OK         0x01
#define BTN_DOWN       0x02
#define BTN_UP         0x04
#define BTN_BACK       0x08
#define BTN_HOME       0x10
#define BTN_START      0x20
#define BTN_COMB2      0x26        // 0b100110 - start + up + down
#define BTN_COMB       0x39        // 0b111001 - start + home + back + ok

/**
 * Read button state and return corresponding key type
 * Handles individual buttons and special combinations
 * 
 * @return KeyType enum value representing the detected key/combination
 */
KeyType get_pressed_key(void) {
    uint8_t btn_state = 0;
    
    // Read all GPIO port G inputs
    uint32_t gpiog_state = Peripherals::GPIOG.ISTAT;
    
    // Read GPIO port E for start button
    uint32_t gpioe_state = Peripherals::GPIOE.ISTAT;
    
    // Check each button (convert to active high logic)
    if ((gpiog_state & KEY_OK_PIN) == 0)    btn_state |= BTN_OK;
    if ((gpiog_state & KEY_DOWN_PIN) == 0)  btn_state |= BTN_DOWN;
    if ((gpiog_state & KEY_UP_PIN) == 0)    btn_state |= BTN_UP;
    if ((gpiog_state & KEY_BACK_PIN) == 0)  btn_state |= BTN_BACK;
    if ((gpiog_state & KEY_HOME_PIN) == 0)  btn_state |= BTN_HOME;
    if ((gpioe_state & KEY_START_PIN) == 0) btn_state |= BTN_START;
    
    // Check for key combinations first (priority over individual keys)
    if (btn_state == BTN_COMB) {
        return KEY_COMB;
    }
    
    if (btn_state == BTN_COMB2) {
        return KEY_COMB2;
    }
    
    // Check individual keys
    switch (btn_state) {
        case BTN_OK:
            return KEY_OK;
        case BTN_DOWN:
            return KEY_DOWN;
        case BTN_UP:
            return KEY_UP;
        case BTN_BACK:
            return KEY_BACK;
        case BTN_HOME:
            return KEY_HOME;
        case BTN_START:
            return KEY_START;
        case 0:
            return KEY_NONE;
        default:
            return KEY_OTHER;
    }
}
```

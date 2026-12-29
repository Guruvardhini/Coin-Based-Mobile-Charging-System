
#include <LiquidCrystal.h>

const int rs = 8, en = 9, d4 = 10, d5 = 11, d6 = 12, d7 = 13;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

int rl = 7;
int ir = 6;
int x = 0;

void setup()
{
    Serial.begin(9600);

    pinMode(rl, OUTPUT);
    pinMode(ir, INPUT);

    digitalWrite(rl, 1);

    lcd.begin(16, 2);
    lcd.print(" WELCOME");
    lcd.setCursor(0, 1);
    lcd.print("COIN:");
}

void loop()
{
    // Serial.println("WELCOME");

    if (digitalRead(ir) == 0)
    {
        delay(500);

        x = 1;

        lcd.setCursor(5, 1);
        lcd.write(x);

        delay(2000);

        if (x == 1)
        {
            digitalWrite(rl, 0);

            for (int i = 300; i >= 0; i--)
            {
                if (digitalRead(ir) == 0)
                {
                    delay(500);
                    i = i + 300;
                }

                lcd.clear();
                lcd.print("Time:" + String(i / 10));
                delay(100);
            }

            digitalWrite(rl, 1);
            delay(500);

            lcd.clear();
            lcd.print(" WELCOME");
            lcd.setCursor(0, 1);
            lcd.print("COIN:");
        }
    }
}

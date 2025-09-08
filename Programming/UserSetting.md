# PFLIGHTの設定方法について

- 現在、設定アプリの実装はありません
- 簡単な変更については`Core/Inc/UserSetting`の各フォルダから変更することができます


## LEDピンの変更について

- `Core/Inc/UserSetting/LEDSetting.hpp`から変更することができます
- 変更したい役割のピンのGPIOxとGPIO_PIN_yを適切に変更してください

## Motorの設定について

- `Core/Inc/UserSetting/MotorSetting.hpp`から変更することができます
- `MotorPWM`構造体(最大・最小回転pwm値)を変更する際には、ESCのキャリブレーションを行ってください

## Servoの設定について

- `Core/Inc/UserSetting/MotorSetting.hpp`から変更することができます
- `ServoPWM`構造体を調整することで、サーボモーターの開閉具合を変更できます

## PIDの設定について

- `Core/Inc/UserSetting/PIDSetting.hpp`から設定することができます
- 各軸の角度・角速度PIDの値を変更することができます
- pidの各ゲインと、I項とD項の最大値、制御周期を調整することができます
- また、madgwickフィルターの制御周期も同様の値になることが多いため、ここで設定します
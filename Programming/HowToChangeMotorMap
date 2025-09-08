# モーターの数や配置の変更について

モーターのpwm調整のみで飛行が可能かつ8発以下であれば、すべてのマルチコプターに対応できるはずです

サポートしていない配置については、独自で計算式を作成することで飛行することができます

具体的には、このようなスロットルと各軸pidの結果と高度pid（未実装）の値からpwm出力値を計算する式です

```cpp
void PWM_Quad::CalcMotor(float throttle, std::array<float,4>& control, uint16_t* motor){

    motor[0] = motor_pwm.min + (throttle + control[0] - control[1] - control[2]);
    motor[1] = motor_pwm.min + (throttle + control[0] + control[1] + control[2]);
    motor[2] = motor_pwm.min + (throttle - control[0] - control[1] + control[2]);
    motor[3] = motor_pwm.min + (throttle - control[0] + control[1] - control[2]);
}
```

## 現在サポートしている配置

- 4発（X型配置）
- 8発（X型上下反転）


## サポートされている配置への変更方法 

- 4発（X型配置）に変更したい場合

### 1. FlightManager.hpp の変更

この中のpwm構造体を実際の計算処理に使用しているため、これを差し替えることで実装可能

```cpp
PWM_Quad pwm;
```

### 2. UserSetting/MotorSetting.hpp の変更


モーター数の設定があるので、この値を適切に変更する
```cpp
constexpr uint8_t motor_count = 4;
```

## サポート外の配置をしたい場合

### 1. MotorUtilty.hppに PWMクラスをpublic継承したクラスを作成する

これをコピーしてクラス名を置き換えてください

```cpp
class ClassName : public PWM {

    public:
        ClassName() = default;
        virtual ~ClassName() = default;

        // Motor関連実装
        uint8_t CheckMotorSetting(uint8_t motor_num) override;
        void InitMotor() override;
        void CalcMotor(float throttle, std::array<float,4>& control, uint16_t* motor_pwm) override;
        void GenerateMotor(uint16_t* motor_pwm) override;
        void MotorStop() override;
        void SetMotorConfig(const MotorTim& tim, const MotorChannel& channel, const MotorPWM& pwm) override;

    private:
        MotorTim motor_tim{};
        MotorChannel motor_channel{};
        MotorPWM motor_pwm{};
};
```

### 2. src/utilsに`PWM_ClassName.cpp`を作成する

すでにサポートしているクラスの実装を参考に計算式を含むプログラムを書いてください

### 3. サポートされている配置と同様の手順を行う

新しい配置は大歓迎ですので、ぜひプルリクエスト等をしていただけると嬉しいです！
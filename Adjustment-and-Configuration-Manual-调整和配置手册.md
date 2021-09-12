# 基本校准和设置步骤
>Essential Calibration and Setup Steps
 
Dirk275 5月11日编辑本页·83次修订 JustSoft翻译

完成组装并加载固件后，您就应该执行无数不少的非常重要的设置和校准工作。除本文提及外还有许多项需要配置，但这里列出的都是必须首先完成的。而且在大多数情况下这些配置和校准无须再次执行，除非您修改的硬件或改进的固件被要求需要重新校准。
>Once you finished the assembly and loading the firmware, you should run through a number of important setup steps and calibrations. There are plenty more things to configure, but the ones listed here should be done initially. And in most cases, you will not have to touch these again unless you modify the hardware or the firmware improves and you are asked to re-calibrate.

1. [输入测试 `Input Test`](#输入测试-input-test)
1. [触摸屏设置 `Touchscreen Setup`](#触摸屏设置-touchscreen-setup)
1. [基本设置 `Basic Setup`](#基本设置-basic-setup)
1. [驻波表反向/正向设置 `SWR Meter Reverse/Forward Orientation`](#swr驻波反向正向功率计-swrpower-meter-reverseforward-orientation)
1. [发射PA校准 `TX PA Calibration`](#pa功率校准-pa-power-calibration)
1. [发射/接收 IQ的平衡校准 `TX/RX IQ Balance Calibration`](#iq-校准-iq-calibration)
1. [驻波/功率计的校准 `SWR/Power Meter Calibration`](#swr功率计的校准-swrpower-meter-calibration)
1. [电压表的校准 `Voltmeter Calibration`](#电压表校准-voltmeter-calibration)
1. [频率的校准 `Frequency Calibration`](#频率校准-frequency-calibration)

## 输入测试 `Input Test`
您应该首先测试所有按钮和编码器是否正常工作。在启动过程中按住任意按钮将带您进入“INPUT TEST SCREEN”。如果每次开机时都出现此屏幕，则说明按钮接线错误或其他硬件问题（焊桥、gpio 引脚故障）。 屏幕上的“Keys Initial”值代表启动时按的键。如果您没有按下按钮，但“Keys Current”和“Keys Initial”仍显示相同的值，则说明该按键被卡住了。正常情况下如果没有按下任何键，“Keys Current”应该是“00000000”。
> You should as first action test if all buttons and encoders are working as expected. Holding down any button during startup will bring you into the "INPUT TEST SCREEN". If this screen comes up each time you power on, you have a badly wired button or another hardware issue (solder bridge, defective gpio pin). The "Keys Initial" value represents the press keys at startup time. If you don't press a button but still "Keys Current" and "Keys Initial" show the same value, you have "stuck" keys. "Keys Current" must be "00000000" if no key is pressed. 

按下每个按钮，看看显示屏是否对此做出相应的反应。
如果您按下某个键，至少屏幕上“Keys Current”的值会改变。 在大多数情况下，您还应该在显示屏上看到按钮的功能名称（在某些配置中，某些按钮没有功能，因此您看不到功能名称）。 转动编码器应该为您提供正确的转动方向和编码器的编号。
> Press each of the buttons and see if the display reacts to this. 
At least the "Keys Current" value must change if you press a key. In most case you should also see the function name of the button shown on the display (in some configurations some buttons don't have a function, then you don't see the function name). Turning the encoders should give you the correct direction of your turning action and the number of the encoder. 

最后但并非最不重要的是，您可以测试屏幕是否响应触摸操作。 即使没有校准，如果您按下触摸屏，您也应该看到一些坐标显示。如果您看到“Touch (no cntlr)”但没有坐标，则是固件无法通过SPI与触摸屏控制器通信。 这通常是接线或硬件问题。
> Last but not least you can test if the screen responds to touch actions. Even without calibration you should see some coordinates display if you press on the touchscreen. 
If you see "Touch (no cntlr)" but no coordinates, then the firmware cannot speak to the touchscreen controller via SPI. This is in general a wiring / hardware issue you should fix. 

## 触摸屏设置 `Touchscreen Setup`
如果您添加了触摸屏连接，请使用以下步骤检查触摸屏是否正常工作
> If you added touchscreen connections, check if the touchscreen is working correctly using the following procedure 

如果您没有安装触摸屏连接，请跳过此步骤。
> Skip this if you don't have the touchscreen connections fitted. 

1. 在触摸屏上按任意位置同时按下电源键启动设备 `Touch screen at any point while simultaneously pressing the boot button to start the machine`
1. 继续保持按住触摸屏直到校准画面出现 `Keep touch screen pressed until screen with calibration information appears`
1. 按照屏幕上的说明进行操作（包括用触控笔或手指触摸触摸屏上的几个点进行校准）`Follow the instructions on the following screens (which involves calibration by touching several points on the touch screen with your touch pen or fingers)`
1. 较准完成后就可以享受触摸屏的功能了！`After the calibration procedure, enjoy the touchscreen functions!`

## 基本设置 `Basic Setup`

*  进入*Standard Menu*，将 _RX/TX Freq Xlate_ 设置为 *RX -12kHz*。 `Go to *Standard Menu*, set _RX/TX Freq Xlate_ to *RX -12kHz*.`
*  如果您没有安装 MCP9801 温度传感器（例如 mcHF 0.6.x），请将 TCXO 设置为 OFF `If you have no MCP9801 temperature sensor fitted (mcHF 0.6.x for instance), set TCXO to OFF`


## SWR驻波/反向/正向功率计 `SWR/Power Meter Reverse/Forward Orientation`
如果您完成了 PA 并且您可以在调谐模式下测量来自 mcHF 的 HF 输出，但是 SWR 表没有显示正确的 SWR 并且 mcHF 的表上没有显示功率，您很可能需要在软件中切换 SWR 表的方向。进入“Configuration Menu”并将“SWR/PWR Meter FWD/REV Swap”设置为“ON”。
> If you finished the PA and you can measure HF output coming out of the mcHF in Tune mode, but SWR meter does not show a proper SWR and no power is shown on the meters of the mcHF, you most likely will have to switch the orientation of the SWR meter in software. Go to the "Configuration" menu and set "SWR/PWR Meter FWD/REV Swap" to "ON". 

## PA功率校准 `PA Power Calibration`
您需要准备好： `What you will need:`
1. 插入Mic/PTT插口的麦克风/PTT手麦或插入Key口的电键 `Operational PTT switch connected to the microphone/ptt connector or CW paddles connected to the CW keyer port`
1. 一块最大量程大于2A的电流表或具有精度最少10mA的电流指示的电源 `An ampere meter OR a power supply with sufficiently accurate current measurement (minium resolution 10mA)`
1. 一个最少10瓦的假负载（建议最好20瓦或更高）。如果没有假负载，也可以用天线替代（PA功率校准就只能在那些天线具有低驻波的频段进行）。 `A dummy load capable of handling at least 10W or more (20W or more recommended). If dummy load is not available, an alternative is an antenna (then calibration should be done only in the antenna bands and with an SWR meter to verify low SWR)`

1. [选件] 射频功率计 `[Optional] HF Power Meter` 
1. [选件] 示波器 `[Optional] Oscilloscope`

### mcHF射频板(直至0.6版本)的基础偏置调整 `Basic BIAS Adjustment for mcHF RF Board (upto version 0.6)`
1. 【可选】连上假负载或天线。实际上现阶段不是必须要接上假负载或天线的，因为如果一切都正常的话理应不会有实际的射频产生。但是为了安全起见也是为了方便下一步的校准工作现在可以接上加假负载或天，反正也不损失什么。 `[Optional] Connect dummy load or antenna. Since no actual RF is being produced if everything goes right, the mcHF doesn't have to be connected to a dummy load or antenna. But to play safe, it doesn't hurt and is required for the next calibration steps anyway.
`
1. 插上手麦或电键 `Connect a microphone or cw paddles to your mchf`
1. 把电流表（2A量程）串入电源正极供电线并打开mcHF `Put an amperemeter in the positive power supply line (range 2A) and switch on mcHF`
1. 换为_LSB_或_USB_模式，不用管在哪个频段 `Choose mode _LSB_ or _USB_, the band is _not_ important.`
1. 确认设备的_Line In_端口没有插入任何东西 `Make sure nothing is connected to the extern line in port of the TRX.`
1. 如果您使用的是带有麦克风的PTT手咪，需要多次长按M3，把发射音频来源修改为“Line In”之一，屏幕上发射音频来源应该显示为L>R(右声道线路输入)或L>L(左声道线路输入)。如果手咪上没有麦克风那么即使MIC(麦克风)为发射音频源也可以。 `If you use a microphone wit PTT switch, choose TX audio input to be coming from one of the "Line In" sources by long pressing M3 (multiple times). The TX audio source should show L>R (line in right channel) or L>L (line in left channel). If no microphone is connected, MIC (microphone) TX audio source will work too.`
1. 进入"PA Configuration Menu"配置项下的"PA Bias"。 `Enter "PA Configuration Menu", "PA Bias".`
1. 这是的值必须是"0"(如果不是 - 在短按PTT后更正为0) `Setting must be "0" (if not - correct it after pressing PTT briefly).`
1. 按下PTT或电键。重要的是这个时候*不应该产生射频输出* `Press PTT or CW paddle. It is important that *no RF is being produced*.`
1. 写下这个时候测量到的电流，作为“开始标记”。确保将PA偏置设置为尽可能的最低值。 `The measured current at this point is the "start mark", write it down. Be sure to have the PA Bias set to the lowest possible value.`
1. 现在调整*PA Bias*设置值，使测量的电流比这个“开始标记”高出 500mA。例如，您在上一步中测量了 460mA，因此目标电流约为 960mA（460+500）。 `Now adjust bias so that measure current is 500mA higher than this "start mark". E.g. you measure 460mA in the previous step, so the target current is around 960mA (460+500).`

#### PA偏置校准的常见问题及解答 `FAQ PA Bias`

##### Q: 即使已经将*PA Bias*值调整为115了，我仍然无法达到 500mA的电流增加。我该怎么办？ `I am not able to reach the 500mA increase even at PA Bias value 115. What can I do?`
A: 请务必使用无缺陷的正品RD16HHF。2只功放MOSFET管中的任何一只出现故障，那很明显的原因就很难达到500mA的电流增加。 `Be sure to use none-defective, genuine RD16HHF. If one of the 2 PA mosfet is defective, for obvious reason, it is difficult to achieve the 500mA current increase.`

##### Q: 我检查过了两只MOSFET都没有问题。我现在能做什么？ `I checked, both MOSFETs are okay. What can I do now?`
A: 有一些RD16HHF管子需要更高的偏置电压才能实现所需的偏置电流。可以参照对偏置电压调节器 U18 的修改。在引脚 1 和 4 之间并入一只 3k3 电阻，可以将偏置电压范围增加 0.8V。如果这仍然不够，使用 2k2，它可以将偏置电压增加 1.2V。如果这些修改仍然不能让您实现 500mA的电流增值，请再次检查MOSFET功放管是否损坏并考虑更换它们。 `Some RD16HHF required a higher bias voltage to achieve the desired bias current. A modification to the bias voltage regulator U18 can help here. A resistor of 3k3 between pin 1 and 4 increases the bias voltage range by 0.8V. If this is still not sufficient use 2k2, which provides an increase of 1.2V. If these modification still not get you into the 500mA, check the PA transistors again and consider replacing them.`
 
### TX: 射频功率调整 `RF Power Adjustment`
在进行此步骤之前，*必须*使用前面的步骤设置好_PA偏置_。
> `Before this step the PA Bias *must* be set using the previous steps.`
必须连接假负载或调谐好的天线。
> `It is mandatory to connect a dummy load or properly tuned antenna.`
您将需要有方法来测量产生的射频功率。 最好是使用一台示波器或合适的射频功率计。 可以使用设备本身的功率计但由于它没有被最初校准，所以只能当作是一个粗略的估计工具。  
> `You will need a way to measure the generated RF power. Best is to use an oscilloscope or proper RF power meter. The power meter of the UHSDR TRX can be used. But since it is not calibrated initially, it is only a rough estimation tool.`

标准的 mcHF 支持从 160m 波段至 10m波段的操作，虽然不建议在PA和天线之间没有LPF的情况下将160m波段信号传输到天线上去，但我们还是建议对从160m至10m波段各个波段都完成校准。
> `The standard mcHF supports 160m to 10m operation, although 160m transmit into an antenna without additional LPF between PA and antenna is not recommended. It is recommended to calibrate all bands from 160m to 10m.`

#### 5W功率调整 `5W Power Adjustments`

mcHF 能够在大多数频段上输出超过 5W 的功率。 然而，最好的信号质量是在 5W 或更小的情况下实现的。
> `The mcHF is able to produce more than 5W on most bands. However, best signal quality is achieved with 5W or less.`
低于 5W 的所有功率档都是根据 5W 的设置而来，因此正确校准 5W 设置非常重要。
> `All power levels below 5W are derived from the 5W settings, thus it is important to calibrate the 5W setting properly.`

1. 选择 LSB 或 USB模式。 `Choose mode LSB or USB.`
1. 将“PA Configuration”菜单中的“Tune Tone”设置为“Single”。 `Set "PA Configuration Menu", "Tune Tone" to "Single".` 
1. 将“PA Configuration”菜单中的“Tune Power Level”设置为“5W”或“as TX PWR”并将TX功率更改为“5W” `Set "PA Configuration Menu", "Tune Power Level" to either "5W" or to "as TX PWR" and change TX power to "5W".`
1. 进入“PA Configuration”菜单下的“*xx*m 5W PWR Adjust”，(将 *xx* 替换为您当前选择的频段 10、12、...、160m)。 只有选择了波段，您才能更改波段的值！ `Enter "PA Configuration Menu", "*xx*m 5W PWR Adjust" (replace *xx* with your bands 10, 12, ... ,160m). You will be able to change the value for a band only if the band is selected!`
1. 按下F5 - "Tune"键。 `Press F5 - "Tune".`
1. 确保在蓝色的“TX power”框中看到“5W”作为功率指示。 如果没有，请参阅步骤 3。 `Make sure you see "5W" as power indication in the blue "TX power" box. If not, see step 3.`
1. 设置增益以达到 5W 的输出功率。 `Set gain to achieve 5W of output power.`
1. 如果输出功率已经接近或超过 5W，并且当前的“5W PWR 调整”设置接近其最小值，请启用“降低低频段功率”选项（频率 < 8MHz）或“降低高频段功率”（ >8 MHz）并重试。 请注意，更改这些选项后，所有受影响频段的调整都需要更新。 `If the output power is already near or over 5W with the current "5W PWR adjust" setting near its minimum, enable the "Reduce power on low bands" option (for frequencies < 8MHz) or "Reduce power on high bands" (>8 MHz) and try again. Note that after changing these options, the adjustments for all affected bands will need to be updated.`
1. 再次按 F5 - “调谐”。 `Press F5 - "Tune" again.`

#### TX: 调整最大射频功率 `Adjustment For Maximum RF Power`
以下是为想要使用全功率“Full Power”的各个频段下设置射频功率的过程，标准 mcHF 支持 160m 到 10m 操作，尽管不建议在 PA 和天线之间没有额外 LPF 的情况下进行 160m 传输。
> `Procedure to setup RF power in `Full Power` menu for each frequency band you intend to use, the standard mcHF supports 160m to 10m operation, although 160m transmit without additional LPF between PA and antenna is not recommended.`

1. 选择 LSB 或 USB 模式 `Choose mode LSB or USB.`
1. 将“PA Configuration”菜单中的“Tune Tone”设置为“Single”。 `Set "PA Configuration Menu", "Tune Tone" to "Single".`
1. 将“PA Configuration”菜单中“Tune Power Level”设置为“Full”或“as TX PWR”并将TX power更改为“Full” `Set "PA Configuration Menu", "Tune Power Level" to either "Full" or to "as TX PWR" and change TX power to "Full"`
1. 进入“PA Configuration”菜单中的“*xx*m Full PWR Adjust”（用您的bands10, 12, ... ,160m 替换*xx*）。只有选择了波段，您才能更改波段的值！ `Enter "PA Configuration Menu", "*xx*m Full PWR Adjust" (replace *xx* with your bands10, 12, ... ,160m). You will be able to change the value for a band only if the band is selected!`
1. 按 F5 - “Tune”按钮 `Press F5 - "Tune".`
1. 确保在蓝色的“TX power”框中看到“Full”作为电源指示。如果没有，请参阅步骤 3。 `Make sure you see "Full" as power indication in the blue "TX power" box. If not, see step 3.`
1. 将增益设置到射频功率保持最大且仅直流电流刚开始增加的点。 `Set the gain up to the point, where RF power stays at maximum and only DC current increases.`
1. 将增益降低回大约 1dB 的射频功率（低至 79%）。为避免 PA 可能出现的不稳定，建议将功率回退 -1.5dB（低至 70%）。 `Reduce the gain back to get approximately 1dB less RF power (down-to 79%). To avoid possible instability of the PA a setting power back -1.5dB (down to 70%) is recommended.`

使用集成的双音信号发生器，您还可以使用示波器调整出漂亮的双音信号，而不是使用上述过程。 使用此方法时，您的最大输出功率设置将较低，因为它会使您保持在 PA 的（更多）线性范围内。
> `Using the integrated two tone signal generator, you can also adjust for nice looking two tone signal with an oscilloscope instead of using the above procedure. You will have lower maximum output power settings when using this method, since it will keep you in the (more) linear range of the PA.`

#### TX: 调整射频功率计 `Adjustment RF Power Meter`
射频功率计应先行校准以显示正确的值。 需要对某些波段而非所有波段进行校准，软件会计算其他波段的值。
> `The RF Power Meter should be calibrated to show proper values. Calibration needs to be done for some but not all bands, the software calculates the values for other bands.`

1. 将模式切换到 LSB 或 USB。 `Choose mode LSB or USB.`
1. 功率选择为5瓦 `Choose 5W power`
1. 进入 "PA Configuration" 菜单，将 "Tune Tone" 设置为 "Single"。 `Set "PA Configuration Menu", "Tune Tone" to "Single".`
1. 进入 "PA Configuration" 菜单，"*xx*m Coupling Adj." 子项(替换其中*xx*为当前的频段，如15, 20, 40, 80 ,160)。您将可以也只能改变这个频段的值。 `Enter "PA Configuration Menu", "*xx*m Coupling Adj." (replace *xx* with 15, 20, 40, 80 ,160). You will be able to change the value for a band only if the band is selected!`
1. 按下 F5 - "Tune"。 `Press F5 - "Tune".` 
1. 将耦合调整值设置到射频功率计显示大约 5W 的点。 `Set the coupling up to the point, where RF power meter shows roughly 5W.`

### TX: FM和数字模式 `FM And Digital Modes` 

请记住发射FM或数字模式信号意味着所选定的功率的连续载波将通过RF端输出。 工作在这类模式下强烈建议功放输出部分具有充分的散热装置。
> Please, keep in mind that transmitting FM or digital modes means there is a continuous carrier of a chosen power present at the RF output. It is highly advisable to have an adequate cooling of PA stage.  

## IQ 校准 `IQ Calibration`
在现实世界中，某些与硬件相关的因素会影响 mcHF 中的模拟 IQ 信号。 它可能不是完全对称的，相位差也可能不完全是 90 度并且或者幅度可能不完全相等。 但在在软件里我们可以使用校准来减少或纠正这个问题。
这需要仔细调整 RX 和 TX 信号路径的 IQ 相位和增益平衡。
从版本 1.5.7 开始的 mcHF 一共提供了3组参数， 其中2组用于在给定的转换模式下接收和发送。 第三组用于在 CW 传输（以及所有其他未转换传输，不推荐）的情况下进行调整。 首先在USB和转换模式下进行调整。 完成后，继续调整 CW 模式。 CW 模式调整不使用频率转换，这些是与 USB 转换模式不同的软件参数，因此请按照调整进行到底。
对于仅接收，现在 [从版本 1.5.8 开始] 能够自动校正 IQ 的相位和幅度不平衡（请参阅点 RX IQ 调整）。
> In the real world certain hardware-related influences affect the analog IQ signal in the mcHF. It is not perfectly symmetrical and the phase may not be exactly 90 degrees and/or the amplitudes may not be exactly equal. In the software domain we can use calibration to reduce/correct this problem.
> This requires careful adjustment of IQ phase and gain balance both for the RX and TX signal path.
The mcHF from version 1.5.7 provides 3 groups of adjustments. 2 groups are for receive and transmission in a given translation mode. The third group is for adjustments in case of CW transmission (and all other untranslated transmission, which is not recommended). First of all make the adjustments in USB and translate mode. When complete, continue through the adjustments for CW mode. The CW mode adjustments do not use frequency translate, these are different software parameters to USB translate mode, so follow the adjustments through to the end.
> For receive only, there is now [Valid from 1.5.8] the ability for an automatically adjusted IQ phase and amplitude imbalance correction (see point RX IQ adjustments).

### TX IQ 调整 [从版本 1.5.2 开始] `TX IQ Adjustments [Valid from 1.5.2]`
您将需要一个可工作在 80m 和 10m 波段的 SSB 接收器，或用于该频率范围的频谱分析仪。
这是针对 -12khz 频率转换的说明。 如果您想使用不同的转换频率，建议在所需的转换模式下执行相应的配置过程。 虽然整体方法相同，但频率会发生变化，因此如果有疑问，我们建议还是使用 -12kHz 频率转换。
> You will need a SSB receiver for 80m and 10m, or an spectrum analyzer for this frequency range. 
The instructions are given for a frequency translation of -12khz. If you want to use a different translation frequency, it is recommended to run the procedure in the desired translation mode. While the overall approach is the same, frequencies will change, so if in doubt, we recommend to stick to -12kHz translation.

##### 所需准备 `Preparation`
1. 设置转换频率为 -12khz `Set the frequency translation to -12khz` 
1. 设置输出功率为 0.5瓦 `Set power to 0.5W`
1. 连接假负载或衰减器，如果没有其他可用的，则使用天线。 `Connect dummy load or attenuator, if nothing else is available, use an antenna.`
1. 注意：整个调试过程中， mcHF 只用于在 **USB 模式**下**传输**信号**！`The mcHF is always used to **transmit** the signal **in USB mode**!`
1. 注意：整个调试过程中，第二台接收机总是用于在 **LSB 模式**下**接收**信号！ `The second receiver is always used to **receive** the signal **in LSB mode**!`
 
##### TX 80m 校准（转换模式） `TX 80m calibration (translated mode)`
1. 将 mcHF 转换到 80m 波段。 `Switch mcHF to 80m band.`
1. 切换到 **USB** 模式。 要从 LSB 切换到 USB，请长按“模式”按钮。 `Switch to **USB** mode. To switch to USB from LSB use a long press on the Mode button.`
1. 将 mcHF 频率设置为 3.624.000 Hz。 `Set the mcHF frequency to 3.624.000 Hz.`
1. 按下F5的“Tune”键。 您现在应该能够在第二台接收机上收听生成的信号（LSB：第二台接收器的显示频率 3.625.500，USB：3.624.000）。 它应该有很好的强度（S9左右）。 `Start "Tune". You should now be able to listen to the generated signal on a second receiver (LSB: Dial Frequency of second receiver 3.625.500, USB: 3.624.000). It should have a good strength (around S9).`
1. 将第二台接收机调至 3.600.000 Hz，**LSB** (!!)。 `Tune second receiver to 3.600.000 Hz, **LSB** (!!).`
1. 您应该能够听到弱得多的音调。 也许您必须将第二台接收机的频率更改为 +/- 500 Hz，以获得正常频率的音调。 频谱分析仪或 IQ 接收器将显示 3.599.250 Hz 附近的微弱信号。 `You should be able to hear a much weaker tone. Maybe you have to change the frequency of second receiver +/- 500 Hz for getting the tone in reasonable frequency. A spectrum analyzer or IQ receiver will show the weak signal around 3.599.250 Hz.`
1. 进入“Configuration”菜单下，“TX IQ Phase (80m)”子项。 `Enter the "Configuration Menu", go to the "TX IQ Phase (80m)" setting.`
1. 现在更改该值，以便不再能听到音调或音调最小。 更改值的方向取决于您的 mcHF，例如 您可能需要设置正值或负值。 `Now change the value so that the tone can no longer be heard or is minimal. The direction to change values depends on your mcHF, e.g. you may need to set a positive or a negative value.`
1. 如果您使用“TX IQ Phase (80m)”找到的最小值，仍然听到一些声音，请使用“TX IQ Balance (80m)”设置进一步降低音调的声音。 `Once you found the minimum using the "TX IQ Phase (80m)", and you still hear something, use the "TX IQ Balance (80m)" setting to further reduce the tone.`
1. 您可以交替微调这两种设置以找到最佳设置。`You may vary both settings alternatively slightly to find the best setting.`

##### TX 10m 校准（转换模式）`TX 10m calibration (translated mode)`
您只需在10m波段重复在80m频段所做的所有步骤。 不过这一次须在 10m 波段并使用 TX IQ Balance/Phase 10m 设置。 USB 初始频率应为 28.124.000 Mhz（用于监测原始 TX 信号的接收为 LSB：28.125.500，USB：28.124.000）。 用于校准目的的第二台接收器的 LSB (!!) 频率是 28.100.000 khz。 频谱分析仪或 IQ 接收器将显示 28.099.250 Hz 附近的微弱信号。
> You simply repeat all steps for the 80m band. Only this time in the 10m band and using the TX IQ Balance/Phase 10m settings. The initial USB frequency should be 28.124.000 Mhz (Receive for monitoring original TX signal is LSB: 28.125.500, USB: 28.124.000).  The second receiver's LSB (!!) frequency for calibration purposes is 28.100.000 khz. A spectrum analyzer or IQ receiver will show the weak signal around 28.099.250 Hz.

##### CW TX 10m/80m 校准 [从版本 1.5.7 开始] `CW TX 10m/80m calibration [from version 1.5.7]`
1. 设置 mcHF 为 USB 模式（没错!) `Set USB mode on mcHF. (Yes!)`
1. 将频率转换模式设置为关闭 `Set Frequency Translation to OFF`
1. 将第二台接收机上的模式设置为 LSB。 `Set LSB mode on second receiver.`
1. 将 mcHF 和第二台接收机设置为 80m 波段，频率为 3624.00 kHz。 调节 80m CW TX IQ/Phase 设置让接收的信号最小。 `Set mcHF and second receiver to 80m: dial frequency 3624.00 kHz. Now minimize received signal using CW TX IQ/Phase settings for 80m.`
1. 针对面板频率 28.124.00 kHz 重复上一步骤，调节 10m CW TX IQ/Phase 设置让接收的信号最小。 `Repeat the last step for dial frequency 28.124.00 kHz and minimize with CW TX IQ/Phase settings for 10m.`
1. 恢复原来设置的转换频率模式 `Restore original frequency translation mode.`

不要使用 CW 进行设置，因为第二个接收器的频率设置会有所不同。 如果可以简单地完成，为什么要使它复杂化？
> Do NOT use CW for setting this because of the settings for frequency of second receiver would differ. Why make it complicate if it can be done simply?
 
##### 20m/15m/10m 以上波段的附加 TX IQ 设置 [始于版本 2.11.79] `Additional TX IQ settings for 20m/15m/10mup calibration [from version 2.11.79]`
如果您不针对 80m 至 10m 之间的波段进行校准，那 80m...10m 之间的所有波段的值将以线性近似计算。 但是行为不是线性的...通过调整这些设置，您将定义更多的路径关键点，以便在整个范围内进行更好的 IQ 计算。 步骤与上述相同。 您必须分别调整 SSB（转换模式）和 CW（无转换模式）。
> If you do not adjust these settings values for all bands between 80m...10m are calculated in linear approximation. But behaviour is not linear... By adjustting these settings you will define more waypoints for a better IQ calculation over the complete range. Procedure is same as mentioned above. You have to adjust for SSB (translated mode) and CW (without translation) seperately.


### RX IQ 调整 [从版本 1.5.2 开始] `RX IQ Adjustments [Valid from 1.5.2]`
有两种方法可以调整 RX 模式下的 IQ 相位和幅度不平衡：
> There are two ways to adjust for IQ phase and amplitude imbalances in RX:

1. 自动 IQ 校正 [从版本 1.5.8 开始]：只需进入“Configuration”菜单并将“RX IQ AUTO CORRECTION”切换为 ON 就可以了， 无需更多调整。 这可以实现高达 65dB 的镜像抑制！ 感谢 Yves HB9EWY 进行了真实可靠的测量！ 如果您认为您可以在 mcHF 上做到比 65dB 更好，则必须手动进行 IQ 相位和幅度不平衡调整：
> 1. Automatic IQ correction [Valid from 1.5.8]: Just go into the Configuration Menu and switch "RX IQ AUTO CORRECTION" to ON. Ready to go! No more adjustments required. This can achieve up to 65dB of mirror rejection! Thanks to Yves HB9EWY for doing a real and reliable measurement! If you believe you can do it better than 65dB with your hands on your mcHF, you will have to do the manual IQ phase and amplitude imbalance adjustment: 

2. 手动 IQ 校正：您需要一个可以工作在 80m 和 10m 波段的信号发生器。 如果您使用带有调谐信号的普通发射器，请在该发射器上使用 **USB** 模式。 在搜索次频上的弱的信号之前，请确保您在原始RX频率上接收到强的主信号！
> 2. Manual IQ correction: You will need a signal generator for 80m and 10m. If you use a normal transmitter with a tune signal, use **USB** mode on that transmitter. Make sure you receive the strong main signal on the original RX frequency before searching the weak signal on the secondary frequency!  

##### 准备 RX 手动 IQ 校正 `Preparation RX Manual IQ correction`
1. 将频率转换为 -12khz（校准后您可以设置任何您想要的值） `Get the frequency translation to -12khz (after calibration you may set any value you want)`
1. 将信号发生器连接到 mcHF（根据信号发生器的输出强度可能需要通过衰减器连接）并确保您可以接收到具有足够但不太高的信号电平的发生器。 `Connect signal generator to mcHF (maybe via attenuator regarding output of signal generator) or make sure you can receive your transmitter with sufficient but not too high signal level.`
1. 将mcHF设置在**USB模式下接收**原始信号**，在LSB模式下接收**次要信号**！ `The mcHF is used to receive the **original signal in USB mode**, the **secondary signal in LSB mode**  !`
1. 信号发生器始终用**给定频率**上**传输**信号载波！ `The signal generator is always used to **transmit** the signal carrier **at the given frequency**! `

##### RX 手动 IQ 校正：80m 校准 `RX Manual IQ correction: 80m calibration`
1. 将信号发生器设置为 80m 频段中的 3.601.000 Hz（如果使用第二个 TRX：USB 模式下的 3.600.000 Hz，请使用调谐模式）。 `Set the signal generator to 3.601.000 Hz in the 80m band (If using a second TRX: 3.600.000 Hz in USB mode, activate Tune mode).`
1. 将 mcHF 切换到 80m 频段 3.600.000 Hz 的频率。 `Switch mcHF to 80m band at 3.600.000 Hz.`
1. 切换到 **USB** 模式。 长按模式按钮切换。 `Switch to **USB** mode. To switch use a long press on the Mode button.`
1. 您应该能够使用 mcHF 接收生成的信号。 `You should be able to receive the generated signal with the mcHF.`
1. 将 mcHF 调谐到 3.624.000 Hz。 `Tune mcHF to 3.624.000 Hz.`
1. 长按“Mode”按钮可切换到 **LSB** 模式 (!!)。 如果音调不正常，可以调整 +/- 500Hz 以获得正常频率的音调。 `Switch to **LSB** mode (!!) by a long press on the Mode button. If necessary, adjust +/- 500Hz for getting tone in reasonable frequency, if not right on spot.`
1. 您应该能够听到弱得多的音调。 `You should be able to hear a much weaker tone.`
1. 进入“Configuration Menu”菜单，进入“RX IQ Phase (80m)”设置。 `Enter the "Configuration Menu", go to the "RX IQ Phase (80m)" setting.`
1. 更改该值，以便不再能听到音调或音调最小。 更改值的方向取决于您的 mcHF，例如 您可能需要设置正值或负值。 `Now change the value so that the tone can no longer be heard or is minimal. The direction to change values depends on your mcHF, e.g. you may need to set a positive or a negative value.`
1. 一旦您使用“RX IQ Phase (80m)”找到最小值，您可能仍会听到一些声音，请使用“RX IQ Balance (80m)”设置进一步降低音调。 `Once you found the minimum using the "RX IQ Phase (80m)", and you may still hear something, use the "RX IQ Balance (80m)" setting to further reduce the tone.`
1. 您可能需要反复交替微调这两种设置以找到最佳设置值。 `You may vary both settings alternatively slightly to find the best setting.`

##### RX 手动 IQ 校正：10m 校准 `RX Manual IQ correction: 10m calibration`
您只需简单地重复为 80m 频段做的步骤，不过在这次需要调整 10m 波段的 RX IQ Balance/Phase 10m 设置。 初始 RX 频率应为 28.100.000 Mhz，**USB**，信号发生器设置为 28.101.000 Hz（TRX：28.100.000，USB，调谐模式）。 mcHF 的次要 RX 频率为 28.124.000 khz **LSB** (!!)。
> You simply repeat all steps for the 80m band. Only this time in the 10m band and using the RX IQ Balance/Phase 10m settings. The initial RX frequency should be 28.100.000 Mhz, **USB**, signal generator set to 28.101.000 Hz (TRX: 28.100.000, USB, Tune Mode). The secondary RX frequency for the mcHF is then 28.124.000 khz **LSB** (!!).


## SWR/功率计的校准 `SWR/Power Meter Calibration`
为了使 SWR/功率计更准确，您可能需要运行以下校准。 默认值通常足以可以使用，但如果校准正确，mcHF 可以相当准确。
> In order to have the SWR/Power meter to be more accurate, you may want to run the calibrations below. Default values are often good enough to start with but the mcHF can be fairly accurate if calibrated properly.

### 校准零功率偏移 `Calibrate Zero Power Offset`
准备工作：您必须对 SWR 硬件电路进行电阻变化修改。 如果您还没有这样做，mcHF 将在引导屏幕中显示一条消息。
> Preparation:  You have to make the resistor-change modification to the SWR hardware circuitry. If you haven't done so, the mcHF will show a message in the boot screen. 

1. 您至少应该已经完成了 PA BIAS 校准。 `You should have done at least the PA BIAS calibration.`
2. 连接好假负载。 安全些总比后悔要好。`Connect dummy load. Better safe than sorry.`
3. 在 "Configuration Menu" 菜单中将 “Pwr. Display mW” 设置为 “ON” `In Configuration Menu set "Pwr. Display mW" to "ON"`
4. 将信号输入设置为 DIG，但不连接 USB 电缆 `Set Input to DIG, with no USB cable connected`
5. 将模式设置为 USB 或 LSB `Set mode to USB or LSB`
6. 按下 PTT 发射键 `Key the transmitter by pressing PTT`
7. 在 "Configuration Menu" 菜单中调整 “Pwr. Det. Null” 设置，使显示的 mW 功率值在 0 和 最大 2 之间闪烁。 不要调的比必要的值更低。 `Adjust in Configuration menu the setting "Pwr. Det. Null" so that the displayed mW power values are flickering between 0 and 2 max. Do not go lower than necessary to achieve that.`
8. 在 "Configuration Menu" 菜单中禁用 “Pwr. Display mW”，不过即使不现在禁用，它也会在下次启动时被自动禁用。 `In Configuration menu disable "Pwr. Display mW". It will be disabled on next boot in any case.`

### 校准功率耦合 `Calibrate Power Coupling`
您需要一个好的功率计或示波器来测量 mcHF 发射的真实功率。
> You will need a good power meter or oscilloscope in order to measure the true power emitted by the mcHF.

1. 您至少应该已经完成了 PA BIAS 校准。 `You should have done at least the PA BIAS calibration.`
1. 连接好了一个至少可以承受5瓦功率的假负载。 `Connect dummy load which can handle at least 5W.`
1. 将输出功率设置为 5瓦。 `Set TX power to 5W.`
1. 在 "Configuration Menu" 菜单中将 “Pwr. Display mW” 设置为 “ON”。 `In Configuration menu enable "Pwr. Display mW".`
1. 将模式设置为 USB 或 LSB `Set mode to USB or LSB`
1. 选择要在 (80m) 内传输的最低频段。 `Select lowest band you want to transmit in (80m).`
1. 进入 "PA Calibration" 菜单中的 “80m Coupling Adj.” 设置项。 `Go to the PA Calibration menu to the "80m  Coupling Adj." setting.`
1. 按下"Tune" 按键。 通过更改设置，尽可能使正向功率和测量功率的显示 mW 值一致。 `Press Tune. Align as closely as possible the displayed mW value for forward power and measured power by changing the setting.`
1. 对 40m (60m)、20m (30m)、15m (10m、12m、17m) 重复此操作。 括号中的波段使用相同的耦合因子。 `Repeat this for 40m (60m), 20m (30m), 15m (10m, 12m, 17m). Bands in parentheses are using the same coupling factor.`

## 电压表校准 `Voltmeter Calibration` ##
电源电压 (12V DC) 被测量并显示在 mcHF 的 LCD 的左下角。 如果显示值不正确，可以进行校准。
> The power supply voltage (12V DC) is measured and displayed in the lower left corner of the mcHF's LCD. Calibrating can be done, if the displayed value isn't correct.

1. 使用数字电压表（分辨率 10mV）测量电源电压或使用具有已知输出电压的精密电源。 `Measure the supply voltage with a digital voltmeter (resolution 10mV) or use a precise power supply with known output voltage.`
2. 进入 "Configuration Menu" 菜单的 "Voltmeter Cal." 子项 `Choose "Voltmeter Cal." in the "Configuration Menu"`
3. 如果显示的电压高于已知的电源电压，请降低设置（默认值：100）直到显示正确的电压。 `If the displayed voltage is higher than the known supply voltage, decrease the setting (default: 100) until the correct voltage is displayed.`
4. 如果显示的电压低于已知的电源电压，请增加设置直到显示正确的电压。`If the displayed voltage is lower than the known supply voltage, increase the setting until the correct voltage is displayed.`
5. 长按“MENU”或“EXIT”按钮（F1）保存配置 `Save configuration by long press on "MENU" or "EXIT" button (F1)`

## 频率校准 `Frequency Calibration`
Si570 校准得相当好，但即使是 10ppm 精度也意味着在 10Mhz 有 100 Hz 误差或在 28Mhz 几乎 300Hz 的频率偏差，好在 mcHF 固件允许微调校准。
> The Si570 is fairly well calibrated, yet even 10ppm accuracy mean 100 Hz @ 10Mhz and almost 300Hz at 28Mhz. The mcHF firmware permits to fine tune the calibration. 

所需设备 `Equipment needed`: 
- 尽可能精确和尽可能高的参考频率信号（单载波，无调制信号或强广播电台）（RX 校准方法） `Either an as exact and as high as possible reference frequency signal (single carrier, no modulated signal OR a strong broadcast station) (RX calibration approach)`
- 或者一个高精度频率计(TX 校准方法)。 `OR a precise frequency counter (TX calibration approach).`
 
准备工作：放置 mcHF 在 TCXO 的正常工作温度（最多可能需要 15 分钟）。
> Preparation: Bring the mcHF upto the normal operating temperature of the TCXO (can take up to 15 minutes).

频率校准可以在 TX 或 RX 模式下完成，并且只能在其中一种模式下完成，而不是同时在这两种模式下完成！ 校准一旦完成并保存即对两者都有效：RX 和 TX。
> Frequency calibration can be done either in TX or in RX mode and has only to be done in one of the modes, not both! The calibration -once done and saved- is then valid for both: RX AND TX.

### TX 校准方法 [从版本 1.5.8 开始] `TX calibration approach  [from firmware 1.5.8]`
1. 设置为 “FM” 模式（FM-N 或 FM-W） `Set a "FM" mode (FM-N or FM-W)`
1. 将信号输入设置为 DIG，但不要连接 USB 线。 或者您也可以使用任何其他输入模式，请确保没有输入信号。 `Set input to DIG, do not connect USB cable. Alternatively you may also use any other input mode, be sure to have no input signal.`
1. 将频率计数器连接到 mcHF 天线端口（通过衰减器） `Connect frequency counter to mcHF Antenna port (via attenuator)`
1. 按下 "Tune" 键 `Start "Tune"`
1. 进入 "Configuration Menu" 菜单 “Frequency Calib.”子项。 更改 PPM 值，使 mcHF 显示屏上显示的频率为频率计数器显示的频率。 `Go into the configuration, item "Frequency Calib.". Now change the PPM value so that frequency counter displays frequency shown on mcHF display.`
1. 长按 "MENU" 或 "EXIT" 按键 (F1) 保存已修改的配置 `Save configuration by long press on "MENU" or "EXIT" button (F1)`

### RX 校准方法 [从版本 1.5.8 开始] `RX calibration approach [from firmware 1.5.8]`
1. 设置调制模式为 "SAM" `Set demodulation mode to "SAM"`
1. 收听 16m 或 19m 频段的中国国际广播电台（白天）。 您可以使用任何其他广播电台，但中国国际广播电台/罗马尼亚国际广播电台以准确的频率而闻名。 许多广播电台并不在准确的频率上，例如 土耳其之声、伊朗之声、大多数（如果不是全部）巴西广播电台等。或者使用频率尽可能高 (28MHz) 的经过良好校准的信号发生器。 `Tune into China Radio International on the 16m or 19m band (do this at daytime). You can take any other broadcast station, but China Radio International/Radio Romania Intl are well known for being exactly on the accurate frequency. Many broadcast stations are NOT on the accurate frequency, e.g. Voice of Turkey, Voice of Iran, most (if not all) Brazilian radio stations etc. Alternatively use a well-calibrated signal generator with a frequency as high as possible (28MHz).`
1. 等待SAM解调器捕获到载波，小频率显示中显示载波频率，小频率显示稳定 `Wait until the SAM demodulator has captured the carrier and the carrier frequency is displayed in the small frequency display and the small frequency display is stable`
1. 进入 "Configuration Menu" 菜单到 “Frequency Calib.”。 调整 PPM 值，直到小频率显示准确显示 xxxxxx.000 Hz `Go into Configuration menu to "Frequency Calib." Adjust the PPM value until the small frequency display shows exactly xxxxxx.000 Hz`
1. 长按 "MENU" 或 "EXIT" 按键 (F1) 保存已修改的配置  `Save configuration by long press on "MENU" or "EXIT" button (F1)`


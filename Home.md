CodeBlocks-Sming-Wizard is a project wizard for the [Code::Blocks](http://codeblocks.org/) IDE to create [Sming](https://github.com/SmingHub/Sming) C++ projects for the ESP8266 embedded micro controller.

![Demo](https://github.com/riban-bw/CodeBlocks-Sming-Wizard/wiki/media/demo.gif)

# Installation

* Clone [git repository](https://github.com/riban-bw/CodeBlocks-Sming-Wizard.git) or unzip [package](https://github.com/riban-bw/CodeBlocks-Sming-Wizard/archive/master.zip) into {CodeBlocks installation directory}/share/codeblocks/templates/wizard
* Edit {CodeBlocks installation directory}/share/CodeBlocks/templates/config.script , adding:

`RegisterWizard(wizProject,     _T("Sming"),        _T("Sming project"),         _T("Embedded Systems"));`

* Set environmental variables:
  - Settings->Environment…
  - Select "Environmental variables" window
  - Create new set (probably optional)
  - Add SMING_HOME={path to SMING_HOME} e.g. SMING_HOME=/home/user/Sming/Sming
  - Add ESP_HOME={path to ESP_HOME} e.g. ESP_HOME=/home/user/Sming/esp-toolkit

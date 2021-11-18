> **WARNING**:
> 
> The documentation below is the documentation for Universal Speedtest v1. 
> 
> For Universal Speedtest v2, visit the new [documentation](https://karel-kryda.gitbook.io/universal-speedtest/)

## Example usage

```js
const {UniversalSpeedTest, SpeedUnits} = require('universal-speedtest');

const SpeedTest = new UniversalSpeedTest({
    measureUpload: true,
    downloadUnit: SpeedUnits.MBps,
    timeout: 60000
});

SpeedTest.runTestByFast().then(result => {
    console.log(`Ping: ${result.ping} ${result.pingUnit}`);
    console.log(`Download speed: ${result.downloadSpeed} ${result.downloadUnit}`);
    console.log(`Upload speed: ${result.uploadSpeed} ${result.uploadUnit}`);
}).catch(e => {
    console.error(e.message);
});
```

## Available Test Pages

|Function              | Page          |
| :--------------------| :------       |
|runTestByFast()       | Fast.com      |
|runTestByNetmetr()    | Netmetr.cz    |
|runTestBySpeedtest()  | Speedtest.net |

## Available Options

|Property                         | Type                 | Default    | Description                                                                   |
| :-------------------------------| :------              | :--------- | :---------------------------------------------------------------------------- |
|measureUpload <sup>**
F**</sup>   | Boolean              | false      | To wait for the upload speed result                                           |
|uploadUnit                       | SpeedUnits / String  | Mbps       | The resulting unit of upload speed                                            |
|downloadUnit                     | SpeedUnits / String  | Mbps       | The resulting unit of download speed                                          |
|timeout                          | Number               | 40000      | Limit how long the speed test can run                                         |
|executablePath                   | String               | -          | Path to the Chrome startup file. You can use it if Puppeteer failed to start. |

**F** only available for Fast.com speed test

## Test result

|Property                          | Type     | Description                   |
| :--------------------------------| :------  | :---------------------------- |
|ping*                             | Number   | Network ping                  |
|downloadSpeed                     | Number   | Network download speed        |
|uploadSpeed*                      | Number   | Network upload speed          |
|pingUnit*                         | String   | Network ping unit             |
|downloadUnit                      | String   | Network download speed unit   |
|uploadUnit*                       | String   | Network upload speed unit     |
|servers <sup>**F**</sup>          | String[] | Location(s) of test server(s) |

\* only available when the "measureUpload" property is set to true

**F** only available for Fast.com speed test
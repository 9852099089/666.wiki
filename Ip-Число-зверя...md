Kate&
![0_2020-04-0202_watermark_сб_29042023_212652](https://user-images.githubusercontent.com/130136939/236938286-4b3cd2f0-667a-4572-bf04-35a714d86045.jpg)
[import { createChart } from 'lightweight-charts';
](https://unpkg.com/lightweight-charts/dist/lightweight-charts.standalone.production.js)
const chart = LightweightCharts.createChart(document.body, { width: 400, height: 300 });
const lineSeries = chart.addLineSeries();
lineSeries.setData([
    { time: '2019-04-11', value: 80.01 },
    { time: '2019-04-12', value: 96.63 },
    { time: '2019-04-13', value: 76.64 },
    { time: '2019-04-14', value: 81.89 },
    { time: '2019-04-15', value: 74.43 },
    { time: '2019-04-16', value: 80.01 },
    { time: '2019-04-17', value: 96.63 },
    { time: '2019-04-18', value: 76.64 },
    { time: '2019-04-19', value: 81.89 },
    { time: '2019-04-20', value: 74.43 },
]);
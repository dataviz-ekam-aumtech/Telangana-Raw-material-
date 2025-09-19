

```sql table
select * from Telangana_Industries_Raw_Material_data.TIRMD
```


```sql district
select distinct district
from Telangana_Industries_Raw_Material_data.TIRMD
```


```sql raw_material_type
select count(raw_material_type) as type
from Telangana_Industries_Raw_Material_data.TIRMD
where district = '${inputs.district.value}'
```

```sql name_of_unit
select count(name_of_unit) as unit
from Telangana_Industries_Raw_Material_data.TIRMD
where district = '${inputs.district.value}'
```


```sql yearly_trend_analysis_across_units
select extract(year from application_filed_date::date) as year, count(name_of_unit) as units
from Telangana_Industries_Raw_Material_data.TIRMD
where district = '${inputs.district.value}'
group by 1
```


```sql Geo_representation_of_districts_by_units
select d.District,d.Latitude,d.Longitude,count(t.name_of_unit) as name
from Telangana_Industries_Raw_Material_data.TIRMD t
join district.districts d
on d.District = t.district
group by 1,2,3
```


```sql Top_10_mandals_acoss_raw_material_type
select mandal,count(raw_material_type) as type
from Telangana_Industries_Raw_Material_data.TIRMD
group by 1
order by 2 desc
limit 10
```


```sql test_data
select mandal as name, type as value
from ${Top_10_mandals_acoss_raw_material_type}
```



<style>
.main-container{
    border-radius: 10px;
    padding: 20px;
    box-shadow: 6px 7px 30px rgba(5, 0, 0, 0.1);
    margin: auto;
    background-color:#D6DAC8;
    margin: 8px;
}

.kpi-container{
    border-radius: 10px;
    padding: 20px;
    box-shadow: 6px 7px 30px rgba(5, 0, 0, 0.1);
    margin: auto;
    text-align: center;
    background-color:#A7B49E;
    margin: 8px;
}

.bar-chart-container{
    border-radius: 10px;
    padding: 20px;
    box-shadow: 6px 7px 30px rgba(5, 0, 0, 0.1);
    margin: auto;
    background-color:#A7B49E;
    margin: 8px;
}

/* Container to hold the carousel items */
.carousel-container {
  position: relative;
  overflow: hidden; /* Hide elements that are out of bounds */

}

/* Styling for each carousel item */
.carousel-item {
  display: none; /* Hide all items by default */
  transition: transform 0.1s ease-in-out; /* Smooth transition for sliding */
}
.carousel-item2 {
 
  transition: transform 0.1s ease-in-out; /* Smooth transition for sliding */
}
.carousel-item3 {
 
  transition: transform 0.1s ease-in-out; /* Smooth transition for sliding */
}
.none{
display: none; /* Hide all items by default */
}

.carousel-item.active {
  display: block; /* Show the active item */
}

/* Pagination controls (optional) */
.pagination-container {
  margin-top: 20px;
  display: flex;
  justify-content: center;
}

.button {
  cursor: pointer;
  border: none;
  padding: 10px 15px;
  margin: 0 5px;
  border-radius: 5px;
}

.button:hover {
  background-color: #B2C9AD;
}
</style>





<div class="main-container">
<h1 style="text-align: center;font-weight:bold; font-size: 25px; margin-bottom: 25px;">Telangana Industries Raw Material  Known Knowns</h1>
<Grid cols=3>
<div class="kpi-container">
<Dropdown
    name=district
    data={district}
    value=district
    title="Districts"
/>
</div>



<div class="kpi-container">
<BigValue 
  data={raw_material_type} 
  value=type
/>
</div>


<div class="kpi-container">
<BigValue 
  data={name_of_unit} 
  value=unit
/>
</div>
</Grid>




<Grid cols=2>
<!-- Area Chart Carousel -->
<div id="areachartCarousel" class="carousel slide bar-chart-container" data-bs-ride="carousel">

  <!-- Carousel Indicators -->
  <div class="carousel-indicators">
    <button type="button" data-bs-target="#areachartCarousel" data-bs-slide-to="0" class="active"></button>
    <button type="button" data-bs-target="#areachartCarousel" data-bs-slide-to="1"></button>
    <button type="button" data-bs-target="#areachartCarousel" data-bs-slide-to="2"></button>
    <button type="button" data-bs-target="#areachartCarousel" data-bs-slide-to="3"></button>
  </div>

  <!-- Carousel Inner -->
  <div class="carousel-inner">

    <!-- Area Chart Slide -->
    <div class="carousel-item active" id="areachart-container" style="padding:20px;">
      <h2 class="text-center font-bold text-lg mb-4">Yearly Trend Analysis Across Units</h2>
      <div id="chart-container" style="width:100%;">
        <AreaChart 
          data={yearly_trend_analysis_across_units}
          x="year"
          y="units"
          labels={true}
          colorPalette={["#556950ff"]}
          echartsOptions={{
            backgroundColor: 'transparent'
          }}
        />
      </div>
    </div>

    <!-- English Story Slide -->
    <div class="carousel-item" id="areachart-story" style="padding:20px;">
      <h2 class="text-center font-bold text-lg mb-4">Yearly Trend Analysis Across Units</h2>
      <p style="text-align: justify;">
        This section presents the annual trend of industrial units based on the year in which applications were filed. The data helps us understand how industrial development has progressed over time in Telangana. By observing the yearly trends, it becomes easier to identify years with significant growth or decline in registrations. This can be correlated with government policies, economic events, or infrastructure improvements. 
        Analysts and policymakers can also use this data to predict future trends and plan for resource allocation accordingly. Regions showing consistent growth may need further investments, whereas districts with stagnant trends could benefit from targeted development programs. The data also allows businesses to explore opportunities in emerging regions. 
        Understanding trends over several years provides a clearer picture of the industrial landscape and can help shape decisions that promote balanced regional development and sustained economic growth across Telangana.
      </p>
    </div>

    <!-- Telugu Story Slide -->
    <div class="carousel-item" id="areachart-story-telugu" style="padding:20px;">
      <h2 class="text-center font-bold text-lg mb-4">యేడు వారీ పరిశ్రమల ధోరణి విశ్లేషణ</h2>
      <p style="text-align: justify;">
        ఈ విభాగం దరఖాస్తు సమర్పించిన సంవత్సరాన్ని ఆధారంగా చేసుకుని పరిశ్రమల వార్షిక ధోరణిని చూపిస్తుంది. తెలంగాణలో పరిశ్రమల అభివృద్ధి కాలక్రమేణా ఎలా మారిందో ఈ డేటా ద్వారా అర్థం చేసుకోవచ్చు. ప్రతి సంవత్సరంలో నమోదైన పరిశ్రమల సంఖ్యను పరిశీలించడం ద్వారా పెరుగుదల లేదా తగ్గుదల ఉన్న సంవత్సరాలను గుర్తించవచ్చు. 
        ప్రభుత్వ విధానాలు, ఆర్థిక పరిస్థితులు, మౌలిక వసతుల అభివృద్ధితో ఈ మార్పులను అనుసంధానించవచ్చు. ఈ సమాచారం ఆధారంగా భవిష్యత్‌లో పెట్టుబడులకు, వనరుల కేటాయింపుకు సరైన ప్రణాళిక రూపొందించవచ్చు. కొన్ని జిల్లాలలో పరిశ్రమలు వేగంగా పెరుగుతుండగా, మరికొన్నింటిలో స్థిరంగా ఉండడం కనిపిస్తుంది. 
        ఇటువంటి ప్రాంతాలను గుర్తించి ప్రత్యేక అభివృద్ధి కార్యక్రమాలను చేపట్టేందుకు ఇది సహాయపడుతుంది. వ్యాపార అవకాశాలను పరిశీలించే వారికి కూడా ఇది విలువైన మార్గదర్శకంగా మారుతుంది. దీర్ఘకాలిక పరిశ్రమల అభివృద్ధిని అర్థం చేసుకుని, సమతుల్య ప్రాంతీయ వృద్ధిని ప్రోత్సహించేందుకు ఈ డేటా ఉపయోగపడుతుంది.
      </p>
    </div>

    <!-- Hindi Story Slide -->
    <div class="carousel-item" id="areachart-story-hindi" style="padding:20px;">
      <h2 class="text-center font-bold text-lg mb-4">वर्षवार औद्योगिक इकाइयों की प्रवृत्ति विश्लेषण</h2>
      <p style="text-align: justify;">
        यह अनुभाग उन औद्योगिक इकाइयों के वार्षिक प्रवृत्तियों का विश्लेषण प्रस्तुत करता है, जो आवेदन दायर करने के वर्ष पर आधारित है। इस डेटा से यह समझने में मदद मिलती है कि तेलंगाना में विभिन्न वर्षों में उद्योगों का विकास किस प्रकार हुआ। 
        वर्षों में पंजीकरण की संख्या में होने वाले उतार-चढ़ाव को देखकर नीति निर्माता उन कारकों का अध्ययन कर सकते हैं जिन्होंने वृद्धि या गिरावट में योगदान दिया। यह आर्थिक योजनाओं, सरकारी पहल, और बुनियादी ढाँचे में सुधार से भी जुड़ा हो सकता है। 
        यह जानकारी भविष्य की योजनाओं के निर्माण और निवेश की प्राथमिकताओं को तय करने में मदद करती है। जिन जिलों में लगातार वृद्धि देखी जाती है, वहाँ अधिक निवेश की आवश्यकता हो सकती है, जबकि स्थिर या धीमी वृद्धि वाले क्षेत्रों के लिए विशेष प्रयास किए जा सकते हैं। 
        यह डेटा व्यवसायों के लिए नए अवसरों की खोज में भी सहायक है। समय के साथ औद्योगिक वृद्धि का विश्लेषण क्षेत्रीय विकास और आर्थिक संतुलन सुनिश्चित करने के लिए महत्वपूर्ण भूमिका निभाता है।
      </p>
    </div>

  </div>
</div>





<div id="treemapCarousel" class="carousel slide bar-chart-container" data-bs-ride="carousel">

  <!-- Carousel Indicators -->
  <div class="carousel-indicators">
    <button type="button" data-bs-target="#treemapCarousel" data-bs-slide-to="0" class="active"></button>
    <button type="button" data-bs-target="#treemapCarousel" data-bs-slide-to="1"></button>
    <button type="button" data-bs-target="#treemapCarousel" data-bs-slide-to="2"></button>
    <button type="button" data-bs-target="#treemapCarousel" data-bs-slide-to="3"></button>
  </div>

  <!-- Carousel Inner -->
  <div class="carousel-inner">
    <!-- TreeMap Chart Slide -->
    <div class="carousel-item active" id="treemap-container">
      <h2 class="text-center font-bold text-lg mb-4">Top 10 Mandals Across Raw Material Type</h2>
      <div id="chart-container" style="width:100%;">
       <ECharts config={
          {
            color: [
              '#42552eff','#6a7b39ff','#abd3abff',
              '#646f5eff','#9b9797ff',
              '#294a34ff','#909c90ff','#42552eff','#3d2828ff',
              '#294a34ff','#b3e0daff'
            ],
            backgroundColor:'transparent',
            tooltip: {
              formatter: '{b}: {c}'
            },
            series: [
              {
                type: 'treemap',
                visibleMin: 300,
                label: {
                  show: true,
                  formatter: '{b}'
                },
                itemStyle: {
                  borderColor: '#fff'
                },
                roam: false,
                nodeClick: false,
                data: [...test_data],
                breadcrumb: {
                  show: false
                }
              }
            ]
          }
        }/>
      </div>
    </div>

    <!-- TreeMap Story Slide (English) -->
    <div class="carousel-item" id="treemap-story" style="padding:20px;">
      <h2 class="text-center font-bold text-lg mb-4">Top 10 Mandals Across Raw Material Type</h2>
      <p style="text-align: justify;">
        This section presents a ranking of the top 10 mandals based on the count of raw material types utilized in industrial activities. It helps stakeholders understand which regions have a higher diversity of raw materials, and which mandals are key hubs for industrial development. By analyzing this data, policymakers and businesses can identify clusters of raw material usage and target investment opportunities accordingly.
        The information is useful for improving supply chain management, enhancing resource distribution, and designing policies that promote balanced industrial growth. Additionally, this dataset provides insights into how local industries are utilizing available resources, which may influence future infrastructure projects and raw material procurement strategies. 
        Understanding mandals with high raw material usage also assists in identifying regions where further development or policy intervention may be required.
      </p>
    </div>

    <!-- TreeMap Story Slide (Telugu) -->
    <div class="carousel-item" id="treemap-story-telugu" style="padding:20px;">
      <h2 class="text-center font-bold text-lg mb-4">కచచద ధా 10 మండలాలు - ముడి పదార్థాల రకం</h2>
      <p style="text-align: justify;">
        ఈ విభాగం పరిశ్రమల కార్యకలాపాలలో ఉపయోగించబడుతున్న ముడి పదార్థాల రకాల ఆధారంగా టాప్ 10 మండలాలను చూపిస్తుంది. 
        విభిన్న ముడి పదార్థాల వినియోగం అధికంగా ఉన్న మండలాలను గుర్తించడం ద్వారా పరిశ్రమల అభివృద్ధిని అర్థం చేసుకోవచ్చు. ఈ సమాచారం పెట్టుబడులకు సరైన ప్రాంతాలను ఎంపిక చేయడంలో మరియు సరఫరా గొలుసును మెరుగుపరచడంలో ఉపయోగపడుతుంది.
        ముడి పదార్థాల సరఫరా మరియు డిమాండ్‌ను సమతుల్యం చేయడానికి ఇది కీలకంగా పనిచేస్తుంది. అంతేకాకుండా, పరిశ్రమల విస్తరణకు సరైన విధానాలను రూపొందించడానికి కూడా ఇది దోహదపడుతుంది.
        స్థానిక పరిశ్రమల అవసరాలను తెలుసుకుని, ప్రభుత్వం మరియు వ్యాపార సంస్థలు సరైన సహకారాలను అందించగలవు. మొత్తం మీద, ఈ డేటా తెలంగాణలో పరిశ్రమల అభివృద్ధికి కొత్త అవకాశాలను కల్పించడంలో సహాయపడుతుంది.
      </p>
    </div>

    <!-- TreeMap Story Slide (Hindi) -->
    <div class="carousel-item" id="treemap-story-hindi">
      <h2 class="text-center font-bold text-lg mb-4">शीर्ष 10 मंडल - कच्चे माल के प्रकार</h2>
      <p style="text-align: justify;">
        यह अनुभाग औद्योगिक गतिविधियों में उपयोग किए जा रहे कच्चे माल के प्रकारों की संख्या के आधार पर शीर्ष 10 मंडलों की रैंकिंग प्रस्तुत करता है। इससे यह समझने में मदद मिलती है कि किन क्षेत्रों में कच्चे माल की विविधता अधिक है और किन क्षेत्रों में औद्योगिक गतिविधियाँ तेज़ हैं।
        यह जानकारी व्यवसायों को सही निवेश स्थल चुनने में मदद करती है और नीति निर्माताओं को संसाधनों के वितरण की योजना बनाने में सहारा देती है। आपूर्ति श्रृंखला को बेहतर बनाने और कच्चे माल की मांग को समझने के लिए यह डेटा महत्वपूर्ण है।
        इससे पता चलता है कि किन क्षेत्रों में औद्योगिक विकास की अधिक संभावना है और कहाँ नीतिगत हस्तक्षेप की आवश्यकता हो सकती है। कुल मिलाकर, यह डेटा तेलंगाना में औद्योगिक विस्तार और आर्थिक विकास की दिशा में एक उपयोगी मार्गदर्शक है।
      </p>
    </div>

  </div>

 

</div>

</Grid>





<div id="mapCarousel" class="carousel slide bar-chart-container" data-bs-ride="carousel">

  <!-- Carousel Indicators -->
  <div class="carousel-indicators">
    <button type="button" data-bs-target="#mapCarousel" data-bs-slide-to="0" class="active"></button>
    <button type="button" data-bs-target="#mapCarousel" data-bs-slide-to="1"></button>
    <button type="button" data-bs-target="#mapCarousel" data-bs-slide-to="2"></button>
    <button type="button" data-bs-target="#mapCarousel" data-bs-slide-to="3"></button>
  </div>

  <!-- Carousel Inner -->
  <div class="carousel-inner">

    <!-- Map Chart Slide -->
    <div class="carousel-item active" id="map-container">
      <h2 class="text-center font-bold text-lg mb-4">Geo Representation of Districts by Units</h2>
      <div id="chart-container" style="width:100%;">
        <PointMap 
          data={Geo_representation_of_districts_by_units} 
          lat="Latitude"
          long="Longitude"
          pointName="District"
          colorPalette={["#556950ff"]}
          value="name"
          height={500}
        />
      </div>
    </div>

    <!-- Map Story Slide (English) -->
    <div class="carousel-item" id="map-story" style="padding:20px;">
      <h2 class="text-center font-bold text-lg mb-4">Geo Representation of Districts by Units</h2>
      <p style="text-align: justify;">
        This section provides a geographical representation of industrial units across different districts in Telangana. The data offers a clear view of how industries are spread across the region, enabling better planning and analysis. Understanding the distribution of industrial units helps stakeholders identify areas with high industrial activity and areas that require further development.
        The geographical visualization also assists in understanding supply chains, logistics, and infrastructure requirements for industries. It supports decision-making for government policies and investments. Moreover, seeing how units are clustered can provide insights into regional strengths and challenges.
        This information is vital for promoting balanced growth and ensuring that industries are not limited to a few key areas but are encouraged to expand into emerging districts. It also helps in tracking how industrial development correlates with employment opportunities and local economic development.
      </p>
    </div>

    <!-- Map Story Slide (Telugu) -->
    <div class="carousel-item" id="map-story-telugu" style="padding:20px;">
      <h2 class="text-center font-bold text-lg mb-4">మండలాల భౌగోళిక ప్రాతినిధ్యం - పరిశ్రమల యూనిట్లు</h2>
      <p style="text-align: justify;">
        ఈ విభాగం తెలంగాణ రాష్ట్రంలోని వివిధ జిల్లాల్లో పరిశ్రమల యూనిట్ల భౌగోళిక పంపిణీని చూపిస్తుంది. 
        పరిశ్రమలు ఎక్కడ ఎంతగా అభివృద్ధి చెందుతున్నాయో అర్థం చేసుకోవడానికి ఈ డేటా ఉపయోగపడుతుంది. ఎక్కువగా పరిశ్రమలు ఉన్న ప్రాంతాలను గుర్తించి, పెట్టుబడులకు సరైన ప్రాంతాలను ఎంపిక చేయడంలో ఇది సహాయపడుతుంది.
        భౌగోళికంగా పరిశ్రమల విస్తరణను తెలుసుకోవడం వల్ల సరఫరా గొలుసులు, రవాణా సౌకర్యాలు మరియు మౌలిక వసతుల అవసరాలను సులభంగా విశ్లేషించవచ్చు. 
        ప్రభుత్వం మరియు వ్యాపార సంస్థలు దీని ఆధారంగా సరైన విధానాలు రూపొందించి, అభివృద్ధికి తగిన చర్యలు తీసుకోవచ్చు.
        పరిశ్రమల కేంద్రీకరణను అర్థం చేసుకోవడం ద్వారా ఉపాధి అవకాశాలను పెంచడం మరియు ప్రాంతీయ అభివృద్ధిని ప్రోత్సహించడం సాధ్యం అవుతుంది. మొత్తం మీద, ఇది పరిశ్రమల వృద్ధిని సమతుల్యం చేయడంలో కీలకంగా ఉపయోగపడే డేటా.
      </p>
    </div>

    <!-- Map Story Slide (Hindi) -->
    <div class="carousel-item" id="map-story-hindi" style="padding:20px;">
      <h2 class="text-center font-bold text-lg mb-4">जिलों का भौगोलिक प्रतिनिधित्व - औद्योगिक इकाइयाँ</h2>
      <p style="text-align: justify;">
        यह अनुभाग विभिन्न जिलों में औद्योगिक इकाइयों के भौगोलिक वितरण को दर्शाता है। यह डेटा यह समझने में मदद करता है कि उद्योग कहाँ कितनी मात्रा में फैले हुए हैं और किन क्षेत्रों में अधिक विकास की संभावना है। 
        इससे नीति निर्माताओं और व्यवसायों को बेहतर निर्णय लेने में सहायता मिलती है। अधिक औद्योगिक गतिविधि वाले जिलों की पहचान कर निवेश और योजनाओं की दिशा तय की जा सकती है।
        आपूर्ति श्रृंखला, परिवहन और बुनियादी ढाँचे की योजना बनाने के लिए भी यह डेटा उपयोगी है। यह समझना कि उद्योग किस तरह से फैले हैं, विकास की दिशा में महत्वपूर्ण भूमिका निभाता है।
        इससे क्षेत्रीय रोजगार बढ़ाने, आर्थिक गतिविधियों को संतुलित करने और नई औद्योगिक संभावनाओं को प्रोत्साहित करने में मदद मिलती है। कुल मिलाकर यह डेटा औद्योगिक विकास और स्थानीय अर्थव्यवस्था के लिए एक महत्वपूर्ण साधन है।
      </p>
    </div>

  </div>

</div>
</div>
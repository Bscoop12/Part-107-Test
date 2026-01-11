<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>FAA Part 107 Practice Test (Scored)</title>
  <style>
    body { font-family: Arial, sans-serif; line-height: 1.4; margin: 24px; }
    h1, h2 { margin-bottom: 8px; }
    .question { margin: 14px 0; padding: 12px; border: 1px solid #ddd; border-radius: 8px; }
    .choices label { display: block; margin: 4px 0; }
    .controls { position: sticky; top: 0; background: #fff; padding: 12px 0; border-bottom: 1px solid #eee; }
    .score { font-size: 1.1em; font-weight: bold; }
    .correct { background: #e7f7ee; }
    .incorrect { background: #fdecea; }
    .answer-key { display: none; }
    .btn { padding: 8px 12px; margin-right: 8px; border: 1px solid #333; background: #fff; border-radius: 6px; cursor: pointer; }
  </style>
</head>
<body>
  <div class="controls">
    <h1>FAA Part 107 Practice Test (Auto-Scored)</h1>
    <button class="btn" onclick="grade()">Submit & Grade</button>
    <button class="btn" onclick="toggleKey()">Toggle Answer Key</button>
    <span id="score" class="score"></span>
  </div>

  <form id="test">

    <h2>Regulations & Operating Rules</h2>

    <div class="question" data-answer="B">
      <p>1. Under Part 107, what is the maximum allowable groundspeed of a small UAS?</p>
      <div class="choices">
        <label><input type="radio" name="q1" value="A"> A. 50 knots</label>
        <label><input type="radio" name="q1" value="B"> B. 87 knots</label>
        <label><input type="radio" name="q1" value="C"> C. 100 knots</label>
        <label><input type="radio" name="q1" value="D"> D. 120 knots</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <div class="question" data-answer="C">
      <p>2. The maximum altitude allowed for a small UAS under Part 107 is:</p>
      <div class="choices">
        <label><input type="radio" name="q2" value="A"> A. 200 feet AGL</label>
        <label><input type="radio" name="q2" value="B"> B. 300 feet AGL</label>
        <label><input type="radio" name="q2" value="C"> C. 400 feet AGL</label>
        <label><input type="radio" name="q2" value="D"> D. 500 feet AGL</label>
      </div>
      <div class="answer-key">Answer: C</div>
    </div>

    <div class="question" data-answer="B">
      <p>3. Operations over people are permitted only when:</p>
      <div class="choices">
        <label><input type="radio" name="q3" value="A"> A. The people are aware of the aircraft</label>
        <label><input type="radio" name="q3" value="B"> B. The people are under a covered structure or inside a stationary vehicle</label>
        <label><input type="radio" name="q3" value="C"> C. The aircraft is less than 5 pounds</label>
        <label><input type="radio" name="q3" value="D"> D. The operation is for commercial purposes</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <div class="question" data-answer="B">
      <p>4. A Remote Pilot in Command (RPIC) must ensure the aircraft:</p>
      <div class="choices">
        <label><input type="radio" name="q4" value="A"> A. Has ADS-B installed</label>
        <label><input type="radio" name="q4" value="B"> B. Is registered and in a condition for safe operation</label>
        <label><input type="radio" name="q4" value="C"> C. Has a transponder</label>
        <label><input type="radio" name="q4" value="D"> D. Is flown only by the owner</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <div class="question" data-answer="C">
      <p>5. Which document must be available to the RPIC upon request?</p>
      <div class="choices">
        <label><input type="radio" name="q5" value="A"> A. Aircraft logbook</label>
        <label><input type="radio" name="q5" value="B"> B. Maintenance records</label>
        <label><input type="radio" name="q5" value="C"> C. Remote Pilot Certificate</label>
        <label><input type="radio" name="q5" value="D"> D. Insurance documentation</label>
      </div>
      <div class="answer-key">Answer: C</div>
    </div>

    <div class="question" data-answer="C">
      <p>6. Who is responsible for determining whether weather conditions are safe for flight?</p>
      <div class="choices">
        <label><input type="radio" name="q6" value="A"> A. Air Traffic Control</label>
        <label><input type="radio" name="q6" value="B"> B. The aircraft manufacturer</label>
        <label><input type="radio" name="q6" value="C"> C. The RPIC</label>
        <label><input type="radio" name="q6" value="D"> D. The visual observer</label>
      </div>
      <div class="answer-key">Answer: C</div>
    </div>

    <div class="question" data-answer="C">
      <p>7. When must a small UAS be registered?</p>
      <div class="choices">
        <label><input type="radio" name="q7" value="A"> A. Only for commercial operations</label>
        <label><input type="radio" name="q7" value="B"> B. Only when flying in controlled airspace</label>
        <label><input type="radio" name="q7" value="C"> C. Before any operation</label>
        <label><input type="radio" name="q7" value="D"> D. Only when flying at night</label>
      </div>
      <div class="answer-key">Answer: C</div>
    </div>

    <div class="question" data-answer="C">
      <p>8. The FAA requires that the RPIC:</p>
      <div class="choices">
        <label><input type="radio" name="q8" value="A"> A. Be at least 21 years old</label>
        <label><input type="radio" name="q8" value="B"> B. Hold a medical certificate</label>
        <label><input type="radio" name="q8" value="C"> C. Have a Remote Pilot Certificate</label>
        <label><input type="radio" name="q8" value="D"> D. Log all flight hours</label>
      </div>
      <div class="answer-key">Answer: C</div>
    </div>

    <div class="question" data-answer="B">
      <p>9. A waiver under Part 107 allows operations:</p>
      <div class="choices">
        <label><input type="radio" name="q9" value="A"> A. Without any limitations</label>
        <label><input type="radio" name="q9" value="B"> B. Outside of certain regulatory restrictions</label>
        <label><input type="radio" name="q9" value="C"> C. Only in Class G airspace</label>
        <label><input type="radio" name="q9" value="D"> D. Only during daylight hours</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <div class="question" data-answer="B">
      <p>10. When operating from a moving vehicle:</p>
      <div class="choices">
        <label><input type="radio" name="q10" value="A"> A. It is never allowed</label>
        <label><input type="radio" name="q10" value="B"> B. It is allowed in sparsely populated areas</label>
        <label><input type="radio" name="q10" value="C"> C. It is allowed only with ATC permission</label>
        <label><input type="radio" name="q10" value="D"> D. It is allowed only under 100 feet AGL</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <h2>Airspace & Charts</h2>

    <div class="question" data-answer="D">
      <p>11. What airspace generally extends from the surface up to 1,200 feet AGL and is uncontrolled?</p>
      <div class="choices">
        <label><input type="radio" name="q11" value="A"> A. Class A</label>
        <label><input type="radio" name="q11" value="B"> B. Class B</label>
        <label><input type="radio" name="q11" value="C"> C. Class E</label>
        <label><input type="radio" name="q11" value="D"> D. Class G</label>
      </div>
      <div class="answer-key">Answer: D</div>
    </div>

    <div class="question" data-answer="B">
      <p>12. Which airspace requires authorization prior to operation?</p>
      <div class="choices">
        <label><input type="radio" name="q12" value="A"> A. Class G</label>
        <label><input type="radio" name="q12" value="B"> B. Class B, C, D, and some Class E</label>
        <label><input type="radio" name="q12" value="C"> C. Only Class B</label>
        <label><input type="radio" name="q12" value="D"> D. Only Class C</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <div class="question" data-answer="D">
      <p>13. What does a magenta dashed line on a sectional chart indicate?</p>
      <div class="choices">
        <label><input type="radio" name="q13" value="A"> A. Class B airspace</label>
        <label><input type="radio" name="q13" value="B"> B. Class C airspace</label>
        <label><input type="radio" name="q13" value="C"> C. Class D airspace</label>
        <label><input type="radio" name="q13" value="D"> D. Class E airspace to the surface</label>
      </div>
      <div class="answer-key">Answer: D</div>
    </div>

    <div class="question" data-answer="C">
      <p>14. A solid blue line surrounding an airport on a sectional chart indicates:</p>
      <div class="choices">
        <label><input type="radio" name="q14" value="A"> A. Class B airspace</label>
        <label><input type="radio" name="q14" value="B"> B. Class C airspace</label>
        <label><input type="radio" name="q14" value="C"> C. Class D airspace</label>
        <label><input type="radio" name="q14" value="D"> D. Class E airspace</label>
      </div>
      <div class="answer-key">Answer: C</div>
    </div>

    <div class="question" data-answer="B">
      <p>15. The lateral dimensions of Class C airspace typically consist of:</p>
      <div class="choices">
        <label><input type="radio" name="q15" value="A"> A. One shelf only</label>
        <label><input type="radio" name="q15" value="B"> B. Two concentric circles</label>
        <label><input type="radio" name="q15" value="C"> C. Three layers extending to 10,000 feet</label>
        <label><input type="radio" name="q15" value="D"> D. A single 5 NM radius</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <div class="question" data-answer="B">
      <p>16. To operate in Class B airspace, the RPIC must:</p>
      <div class="choices">
        <label><input type="radio" name="q16" value="A"> A. Maintain visual line of sight only</label>
        <label><input type="radio" name="q16" value="B"> B. Obtain prior authorization from ATC</label>
        <label><input type="radio" name="q16" value="C"> C. Remain below 200 feet</label>
        <label><input type="radio" name="q16" value="D"> D. Use a visual observer</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <div class="question" data-answer="A">
      <p>17. What does “AGL” mean?</p>
      <div class="choices">
        <label><input type="radio" name="q17" value="A"> A. Above Ground Level</label>
        <label><input type="radio" name="q17" value="B"> B. Above General Level</label>
        <label><input type="radio" name="q17" value="C"> C. Airspace Governing Limit</label>
        <label><input type="radio" name="q17" value="D"> D. Altitude Guideline Level</label>
      </div>
      <div class="answer-key">Answer: A</div>
    </div>

    <div class="question" data-answer="B">
      <p>18. A temporary flight restriction (TFR) is issued to:</p>
      <div class="choices">
        <label><input type="radio" name="q18" value="A"> A. Increase airport traffic flow</label>
        <label><input type="radio" name="q18" value="B"> B. Restrict operations in specific areas temporarily</label>
        <label><input type="radio" name="q18" value="C"> C. Authorize night operations</label>
        <label><input type="radio" name="q18" value="D"> D. Designate new Class D airspace</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <div class="question" data-answer="B">
      <p>19. Which source provides real-time airspace restrictions?</p>
      <div class="choices">
        <label><input type="radio" name="q19" value="A"> A. Sectional charts only</label>
        <label><input type="radio" name="q19" value="B"> B. NOTAMs and TFRs</label>
        <label><input type="radio" name="q19" value="C"> C. Airport directories</label>
        <label><input type="radio" name="q19" value="D"> D. Aircraft manuals</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <div class="question" data-answer="B">
      <p>20. The surface area of Class D airspace normally extends upward to:</p>
      <div class="choices">
        <label><input type="radio" name="q20" value="A"> A. 1,200 feet AGL</label>
        <label><input type="radio" name="q20" value="B"> B. 2,500 feet AGL</label>
        <label><input type="radio" name="q20" value="C"> C. 4,000 feet AGL</label>
        <label><input type="radio" name="q20" value="D"> D. 10,000 feet MSL</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <h2>Weather & Meteorology</h2>

    <div class="question" data-answer="C">
      <p>21. What type of cloud formation is most commonly associated with thunderstorms?</p>
      <div class="choices">
        <label><input type="radio" name="q21" value="A"> A. Stratus</label>
        <label><input type="radio" name="q21" value="B"> B. Cumulus</label>
        <label><input type="radio" name="q21" value="C"> C. Cumulonimbus</label>
        <label><input type="radio" name="q21" value="D"> D. Cirrus</label>
      </div>
      <div class="answer-key">Answer: C</div>
    </div>

    <div class="question" data-answer="C">
      <p>22. What weather condition may be indicated by rapidly building cumulus clouds?</p>
      <div class="choices">
        <label><input type="radio" name="q22" value="A"> A. Stable air</label>
        <label><input type="radio" name="q22" value="B"> B. Clear skies</label>
        <label><input type="radio" name="q22" value="C"> C. Turbulence and possible thunderstorms</label>
        <label><input type="radio" name="q22" value="D"> D. Low visibility only</label>
      </div>
      <div class="answer-key">Answer: C</div>
    </div>

    <div class="question" data-answer="B">
      <p>23. Wind direction in a METAR report indicates:</p>
      <div class="choices">
        <label><input type="radio" name="q23" value="A"> A. The direction the wind is going</label>
        <label><input type="radio" name="q23" value="B"> B. The direction the wind is coming from</label>
        <label><input type="radio" name="q23" value="C"> C. The direction of aircraft movement</label>
        <label><input type="radio" name="q23" value="D"> D. The strongest gust direction</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <div class="question" data-answer="A">
      <p>24. What does “10SM” in a METAR mean?</p>
      <div class="choices">
        <label><input type="radio" name="q24" value="A"> A. 10 statute miles visibility</label>
        <label><input type="radio" name="q24" value="B"> B. 10 knots surface wind</label>
        <label><input type="radio" name="q24" value="C"> C. 10 storm magnitude</label>
        <label><input type="radio" name="q24" value="D"> D. 10 minutes since last report</label>
      </div>
      <div class="answer-key">Answer: A</div>
    </div>

    <div class="question" data-answer="B">
      <p>25. Which condition is most likely to cause loss of control for a small UAS?</p>
      <div class="choices">
        <label><input type="radio" name="q25" value="A"> A. Light mist</label>
        <label><input type="radio" name="q25" value="B"> B. Wind shear and gusts</label>
        <label><input type="radio" name="q25" value="C"> C. High humidity</label>
        <label><input type="radio" name="q25" value="D"> D. Clear skies</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <div class="question" data-answer="B">
      <p>26. What does a high density altitude indicate?</p>
      <div class="choices">
        <label><input type="radio" name="q26" value="A"> A. Better aircraft performance</label>
        <label><input type="radio" name="q26" value="B"> B. Reduced aircraft performance</label>
        <label><input type="radio" name="q26" value="C"> C. Increased lift</label>
        <label><input type="radio" name="q26" value="D"> D. Lower temperature</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <div class="question" data-answer="B">
      <p>27. What is a microburst?</p>
      <div class="choices">
        <label><input type="radio" name="q27" value="A"> A. A light rain event</label>
        <label><input type="radio" name="q27" value="B"> B. A short-duration downdraft causing strong surface winds</label>
        <label><input type="radio" name="q27" value="C"> C. A type of fog</label>
        <label><input type="radio" name="q27" value="D"> D. A cloud layer</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <div class="question" data-answer="B">
      <p>28. The presence of fog indicates:</p>
      <div class="choices">
        <label><input type="radio" name="q28" value="A"> A. High pressure and unstable air</label>
        <label><input type="radio" name="q28" value="B"> B. Low visibility and saturated air</label>
        <label><input type="radio" name="q28" value="C"> C. Thunderstorm activity</label>
        <label><input type="radio" name="q28" value="D"> D. Strong winds</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <div class="question" data-answer="B">
      <p>29. Which condition would most likely produce turbulence?</p>
      <div class="choices">
        <label><input type="radio" name="q29" value="A"> A. Temperature inversion</label>
        <label><input type="radio" name="q29" value="B"> B. Convective activity</label>
        <label><input type="radio" name="q29" value="C"> C. Clear skies and calm winds</label>
        <label><input type="radio" name="q29" value="D"> D. High humidity only</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <div class="question" data-answer="B">
      <p>30. What is the primary cause of wind?</p>
      <div class="choices">
        <label><input type="radio" name="q30" value="A"> A. Earth’s rotation</label>
        <label><input type="radio" name="q30" value="B"> B. Differences in air pressure</label>
        <label><input type="radio" name="q30" value="C"> C. Ocean currents</label>
        <label><input type="radio" name="q30" value="D"> D. Magnetic fields</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <h2>Aircraft Performance & Loading</h2>

    <div class="question" data-answer="B">
      <p>31. Increasing weight on a small UAS will generally:</p>
      <div class="choices">
        <label><input type="radio" name="q31" value="A"> A. Increase battery endurance</label>
        <label><input type="radio" name="q31" value="B"> B. Decrease performance and flight time</label>
        <label><input type="radio" name="q31" value="C"> C. Improve maneuverability</label>
        <label><input type="radio" name="q31" value="D"> D. Reduce wind effects</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <div class="question" data-answer="B">
      <p>32. A battery near depletion may cause:</p>
      <div class="choices">
        <label><input type="radio" name="q32" value="A"> A. Increased lift</label>
        <label><input type="radio" name="q32" value="B"> B. Reduced power and potential crash</label>
        <label><input type="radio" name="q32" value="C"> C. Improved endurance</label>
        <label><input type="radio" name="q32" value="D"> D. Stronger signal</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <div class="question" data-answer="B">
      <p>33. How does high temperature affect UAS performance?</p>
      <div class="choices">
        <label><input type="radio" name="q33" value="A"> A. Improves battery life</label>
        <label><input type="radio" name="q33" value="B"> B. Reduces air density and performance</label>
        <label><input type="radio" name="q33" value="C"> C. Has no effect</label>
        <label><input type="radio" name="q33" value="D"> D. Increases thrust</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <div class="question" data-answer="B">
      <p>34. Payload added to a UAS affects:</p>
      <div class="choices">
        <label><input type="radio" name="q34" value="A"> A. Maximum altitude only</label>
        <label><input type="radio" name="q34" value="B"> B. Battery life and handling</label>
        <label><input type="radio" name="q34" value="C"> C. GPS accuracy</label>
        <label><input type="radio" name="q34" value="D"> D. Airspace classification</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <div class="question" data-answer="B">
      <p>35. Center of gravity outside manufacturer limits may cause:</p>
      <div class="choices">
        <label><input type="radio" name="q35" value="A"> A. Improved stability</label>
        <label><input type="radio" name="q35" value="B"> B. Reduced controllability</label>
        <label><input type="radio" name="q35" value="C"> C. Increased endurance</label>
        <label><input type="radio" name="q35" value="D"> D. Better camera performance</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <h2>Operations & Safety</h2>

    <div class="question" data-answer="B">
      <p>36. Visual line of sight means the RPIC:</p>
      <div class="choices">
        <label><input type="radio" name="q36" value="A"> A. Can use binoculars</label>
        <label><input type="radio" name="q36" value="B"> B. Must see the aircraft with unaided vision</label>
        <label><input type="radio" name="q36" value="C"> C. May rely solely on FPV cameras</label>
        <label><input type="radio" name="q36" value="D"> D. Must maintain radar contact</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <div class="question" data-answer="B">
      <p>37. Night operations are permitted when:</p>
      <div class="choices">
        <label><input type="radio" name="q37" value="A"> A. No additional requirements apply</label>
        <label><input type="radio" name="q37" value="B"> B. The aircraft has anti-collision lighting</label>
        <label><input type="radio" name="q37" value="C"> C. ATC permission is not needed</label>
        <label><input type="radio" name="q37" value="D"> D. Only below 100 feet</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <div class="question" data-answer="C">
      <p>38. A visual observer (VO) is responsible for:</p>
      <div class="choices">
        <label><input type="radio" name="q38" value="A"> A. Operating the flight controls</label>
        <label><input type="radio" name="q38" value="B"> B. Communicating with ATC</label>
        <label><input type="radio" name="q38" value="C"> C. Assisting in see-and-avoid</label>
        <label><input type="radio" name="q38" value="D"> D. Filing flight plans</label>
      </div>
      <div class="answer-key">Answer: C</div>
    </div>

    <div class="question" data-answer="B">
      <p>39. A preflight inspection ensures:</p>
      <div class="choices">
        <label><input type="radio" name="q39" value="A"> A. Legal compliance only</label>
        <label><input type="radio" name="q39" value="B"> B. Aircraft airworthiness and safety</label>
        <label><input type="radio" name="q39" value="C"> C. Increased GPS accuracy</label>
        <label><input type="radio" name="q39" value="D"> D. Faster speeds</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <div class="question" data-answer="C">
      <p>40. The RPIC may deviate from Part 107 rules in an emergency:</p>
      <div class="choices">
        <label><input type="radio" name="q40" value="A"> A. Never</label>
        <label><input type="radio" name="q40" value="B"> B. Only with ATC approval</label>
        <label><input type="radio" name="q40" value="C"> C. When necessary to address the emergency</label>
        <label><input type="radio" name="q40" value="D"> D. Only during daylight</label>
      </div>
      <div class="answer-key">Answer: C</div>
    </div>

    <div class="question" data-answer="B">
      <p>41. If a UAS experiences a flyaway, the RPIC should:</p>
      <div class="choices">
        <label><input type="radio" name="q41" value="A"> A. Continue flight as planned</label>
        <label><input type="radio" name="q41" value="B"> B. Immediately notify ATC if in controlled airspace</label>
        <label><input type="radio" name="q41" value="C"> C. Ignore the issue</label>
        <label><input type="radio" name="q41" value="D"> D. Only log it later</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <div class="question" data-answer="B">
      <p>42. Which factor is most important in determining safe operations?</p>
      <div class="choices">
        <label><input type="radio" name="q42" value="A"> A. Camera resolution</label>
        <label><input type="radio" name="q42" value="B"> B. Weather, airspace, and environment</label>
        <label><input type="radio" name="q42" value="C"> C. Payload weight alone</label>
        <label><input type="radio" name="q42" value="D"> D. Flight duration only</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <div class="question" data-answer="B">
      <p>43. What is the minimum required visibility for Part 107 operations?</p>
      <div class="choices">
        <label><input type="radio" name="q43" value="A"> A. 1 statute mile</label>
        <label><input type="radio" name="q43" value="B"> B. 3 statute miles</label>
        <label><input type="radio" name="q43" value="C"> C. 5 statute miles</label>
        <label><input type="radio" name="q43" value="D"> D. 10 statute miles</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <div class="question" data-answer="A">
      <p>44. Cloud clearance requirements are:</p>
      <div class="choices">
        <label><input type="radio" name="q44" value="A"> A. 200 feet below, 500 feet above, 2,000 feet horizontal</label>
        <label><input type="radio" name="q44" value="B"> B. 100 feet below, 300 feet above, 1,000 feet horizontal</label>
        <label><input type="radio" name="q44" value="C"> C. 500 feet below, 1,000 feet above, 2,000 feet horizontal</label>
        <label><input type="radio" name="q44" value="D"> D. No cloud requirements exist</label>
      </div>
      <div class="answer-key">Answer: A</div>
    </div>

    <div class="question" data-answer="B">
      <p>45. The maximum allowable groundspeed of a small UAS is:</p>
      <div class="choices">
        <label><input type="radio" name="q45" value="A"> A. 50 knots</label>
        <label><input type="radio" name="q45" value="B"> B. 87 knots</label>
        <label><input type="radio" name="q45" value="C"> C. 100 knots</label>
        <label><input type="radio" name="q45" value="D"> D. 120 knots</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <h2>CRM & Risk</h2>

    <div class="question" data-answer="B">
      <p>46. Crew Resource Management (CRM) focuses on:</p>
      <div class="choices">
        <label><input type="radio" name="q46" value="A"> A. Equipment upgrades</label>
        <label><input type="radio" name="q46" value="B"> B. Human factors and teamwork</label>
        <label><input type="radio" name="q46" value="C"> C. Navigation systems</label>
        <label><input type="radio" name="q46" value="D"> D. Battery technology</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <div class="question" data-answer="A">
      <p>47. “IMSAFE” stands for:</p>
      <div class="choices">
        <label><input type="radio" name="q47" value="A"> A. Illness, Medication, Stress, Alcohol, Fatigue, Emotion</label>
        <label><input type="radio" name="q47" value="B"> B. Inspection, Maintenance, Safety, Altitude, Flight, Equipment</label>
        <label><input type="radio" name="q47" value="C"> C. Instrument, Maneuver, Stability, Airspace, Fuel, Endurance</label>
        <label><input type="radio" name="q47" value="D"> D. Information, Map, Signal, Airspace, Flight, Environment</label>
      </div>
      <div class="answer-key">Answer: A</div>
    </div>

    <div class="question" data-answer="B">
      <p>48. Which factor most affects human performance?</p>
      <div class="choices">
        <label><input type="radio" name="q48" value="A"> A. Altitude only</label>
        <label><input type="radio" name="q48" value="B"> B. Fatigue and stress</label>
        <label><input type="radio" name="q48" value="C"> C. Camera quality</label>
        <label><input type="radio" name="q48" value="D"> D. Airspace class</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <div class="question" data-answer="B">
      <p>49. A distracted RPIC increases the risk of:</p>
      <div class="choices">
        <label><input type="radio" name="q49" value="A"> A. Faster flights</label>
        <label><input type="radio" name="q49" value="B"> B. Midair collision</label>
        <label><input type="radio" name="q49" value="C"> C. Better situational awareness</label>
        <label><input type="radio" name="q49" value="D"> D. Improved endurance</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <div class="question" data-answer="C">
      <p>50. Which is an example of poor aeronautical decision-making?</p>
      <div class="choices">
        <label><input type="radio" name="q50" value="A"> A. Delaying flight due to high winds</label>
        <label><input type="radio" name="q50" value="B"> B. Conducting preflight checks</label>
        <label><input type="radio" name="q50" value="C"> C. Flying despite deteriorating weather</label>
        <label><input type="radio" name="q50" value="D"> D. Checking NOTAMs</label>
      </div>
      <div class="answer-key">Answer: C</div>
    </div>

    <h2>Emergency & Reporting</h2>

    <div class="question" data-answer="C">
      <p>51. A serious injury involving a UAS must be reported to the FAA within:</p>
      <div class="choices">
        <label><input type="radio" name="q51" value="A"> A. 5 days</label>
        <label><input type="radio" name="q51" value="B"> B. 10 days</label>
        <label><input type="radio" name="q51" value="C"> C. 24 hours</label>
        <label><input type="radio" name="q51" value="D"> D. 48 hours</label>
      </div>
      <div class="answer-key">Answer: C</div>
    </div>

    <div class="question" data-answer="B">
      <p>52. An accident resulting in property damage exceeding $500 must be:</p>
      <div class="choices">
        <label><input type="radio" name="q52" value="A"> A. Logged only</label>
        <label><input type="radio" name="q52" value="B"> B. Reported to the FAA</label>
        <label><input type="radio" name="q52" value="C"> C. Ignored</label>
        <label><input type="radio" name="q52" value="D"> D. Reported only if in controlled airspace</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <div class="question" data-answer="B">
      <p>53. If your aircraft loses GPS signal:</p>
      <div class="choices">
        <label><input type="radio" name="q53" value="A"> A. Immediately climb</label>
        <label><input type="radio" name="q53" value="B"> B. Switch to manual control if possible</label>
        <label><input type="radio" name="q53" value="C"> C. Continue using autopilot</label>
        <label><input type="radio" name="q53" value="D"> D. Increase speed</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <div class="question" data-answer="B">
      <p>54. What is the first priority in any emergency?</p>
      <div class="choices">
        <label><input type="radio" name="q54" value="A"> A. Protect the aircraft</label>
        <label><input type="radio" name="q54" value="B"> B. Protect people and property</label>
        <label><input type="radio" name="q54" value="C"> C. Continue the mission</label>
        <label><input type="radio" name="q54" value="D"> D. Contact ATC first</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <div class="question" data-answer="B">
      <p>55. A lost-link scenario should be:</p>
      <div class="choices">
        <label><input type="radio" name="q55" value="A"> A. Ignored</label>
        <label><input type="radio" name="q55" value="B"> B. Planned for before flight</label>
        <label><input type="radio" name="q55" value="C"> C. Only handled by the manufacturer</label>
        <label><input type="radio" name="q55" value="D"> D. Logged after landing</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <h2>Miscellaneous</h2>

    <div class="question" data-answer="B">
      <p>56. What does LAANC provide?</p>
      <div class="choices">
        <label><input type="radio" name="q56" value="A"> A. Weather forecasts</label>
        <label><input type="radio" name="q56" value="B"> B. Automated airspace authorization</label>
        <label><input type="radio" name="q56" value="C"> C. Aircraft registration</label>
        <label><input type="radio" name="q56" value="D"> D. Battery monitoring</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <div class="question" data-answer="D">
      <p>57. Which operations require a waiver under Part 107?</p>
      <div class="choices">
        <label><input type="radio" name="q57" value="A"> A. Flying over people</label>
        <label><input type="radio" name="q57" value="B"> B. Beyond visual line of sight</label>
        <label><input type="radio" name="q57" value="C"> C. Night operations without lighting</label>
        <label><input type="radio" name="q57" value="D"> D. All of the above</label>
      </div>
      <div class="answer-key">Answer: D</div>
    </div>

    <div class="question" data-answer="B">
      <p>58. What is “see and avoid”?</p>
      <div class="choices">
        <label><input type="radio" name="q58" value="A"> A. Radar-based collision avoidance</label>
        <label><input type="radio" name="q58" value="B"> B. The responsibility to visually detect and avoid other aircraft</label>
        <label><input type="radio" name="q58" value="C"> C. GPS-based navigation</label>
        <label><input type="radio" name="q58" value="D"> D. Automated flight only</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <div class="question" data-answer="B">
      <p>59. The FAA’s primary concern with UAS operations is:</p>
      <div class="choices">
        <label><input type="radio" name="q59" value="A"> A. Photography quality</label>
        <label><input type="radio" name="q59" value="B"> B. Public safety and airspace integration</label>
        <label><input type="radio" name="q59" value="C"> C. Speed performance</label>
        <label><input type="radio" name="q59" value="D"> D. Commercial profit</label>
      </div>
      <div class="answer-key">Answer: B</div>
    </div>

    <div class="question" data-answer="C">
      <p>60. Who has final authority over the operation of a small UAS?</p>
      <div class="choices">
        <label><input type="radio" name="q60" value="A"> A. The visual observer</label>
        <label><input type="radio" name="q60" value="B"> B. Air Traffic Control</label>
        <label><input type="radio" name="q60" value="C"> C. The Remote Pilot in Command</label>
        <label><input type="radio" name="q60" value="D"> D. The aircraft owner</label>
      </div>
      <div class="answer-key">Answer: C</div>
    </div>

  </form>

  <script>
    function grade() {
      const questions = document.querySelectorAll('.question');
      let correct = 0;
      let answered = 0;
      questions.forEach(q => {
        q.classList.remove('correct', 'incorrect');
        const ans = q.getAttribute('data-answer');
        const checked = q.querySelector('input[type="radio"]:checked');
        if (checked) {
          answered++;
          if (checked.value === ans) {
            correct++;
            q.classList.add('correct');
          } else {
            q.classList.add('incorrect');
          }
        }
      });
      const total = questions.length;
      const scorePct = Math.round((correct / total) * 100);
      document.getElementById('score').textContent = `Score: ${correct}/${total} (${scorePct}%) | Answered: ${answered}/${total}`;
      // reveal key after grading
      document.querySelectorAll('.answer-key').forEach(k => k.style.display = 'block');
    }

    function toggleKey() {
      document.querySelectorAll('.answer-key').forEach(k => {
        k.style.display = (k.style.display === 'none' || k.style.display === '') ? 'block' : 'none';
      });
    }
  </script>
</body>
</html>

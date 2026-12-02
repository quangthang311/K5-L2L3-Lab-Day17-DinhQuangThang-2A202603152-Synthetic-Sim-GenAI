# Ảnh sinh bằng AI
- **Công cụ tạo prompt:** Gemini. Dùng các gợi ý trong `SCENARIO.md` làm cơ sở để viết prompt cho từng nhóm.
- **Công cụ / model tạo ảnh:** Google Flow, model Nano Banana Pro.
- **Prompt:** Prompt được xây dựng theo 5 chủ đề:
  - **G1:** Trẻ em bất ngờ bước ra từ sau xe buýt đang đỗ trong khu dân cư.
 * G1.1 (Nắng gắt ban ngày, trẻ chạy bất ngờ):
   > POV dashcam footage from inside a car windshield, 140-degree wide-angle lens with slight barrel distortion, a residential street in Vietnam under harsh midday sunlight. A blue and yellow city bus is parked on the right curb, blocking the view. Suddenly, a 7-year-old Vietnamese boy in casual shorts and t-shirt steps out abruptly from behind the front of the parked bus onto the asphalt road. Several scooters and motorbikes are passing by in the left lane. Strong harsh shadows, slight motion blur on the moving child, visible windshield reflection, digital timestamp in the corner, raw unedited dashcam quality.
   >
 * G1.2 (Giờ tan học buổi chiều, học sinh mặc đồng phục):
   > Front windshield dashcam photo, wide-angle view of a busy school zone street in Hanoi during late afternoon. A large public transit bus is stopped at a bus stop, partially obscuring the sidewalk. A young Vietnamese schoolgirl wearing a white uniform shirt and red scarf walks out blindly from behind the parked bus into the traffic lane. Parents on motorbikes waiting nearby, tangled overhead electrical wires, Vietnamese shop signs in the background. Warm golden hour lighting, slight lens glare, authentic low-dynamic-range dashcam sensor look.
   >
 * G1.3 (Trời âm u, trẻ đuổi theo bóng từ sau xe khách):
   > Dashcam video frame capture, narrow two-lane neighborhood road in Vietnam on an overcast, gloomy day. A white 16-seater minibus is parked awkwardly on the side of the road. A small child suddenly dashes out from behind the rear of the parked minibus chasing a rolling plastic ball, creating an immediate collision hazard. Flat diffused lighting, realistic street potholes and faded road markings, slight camera vibration blur, grainy CCTV-style dashcam texture.
   >
 * G1.4 (Trạm dừng xe buýt ngoại ô, hai trẻ đi khuất tầm nhìn):
   > Wide-angle dashcam perspective, suburban avenue in Vietnam during late afternoon shadows. A green city bus is pulled over at a crowded bus shelter. Two Vietnamese children emerge together from the blind spot behind the bus, about to cross the street while a scooter swerves to avoid them. High-contrast lighting between shaded sidewalk and bright road, authentic urban clutter, realistic color profile of a budget car dashcam.
   >
  - **G2:** Đường phố ban đêm mưa, người đi bộ qua đường và mặt đường ướt phản chiếu ánh đèn.
  * G2.1 (Đêm mưa lớn, người mặc áo mưa tối màu):
   > Nighttime dashcam photo taken through a wet car windshield during a heavy downpour on a Hanoi street. Windshield wipers are mid-sweep, leaving water streaks and raindrops on the glass. A pedestrian wearing a dark navy raincoat is jaywalking across the multi-lane road without a crosswalk. Intense blinding glare from oncoming car headlights and red taillights reflecting vividly off the soaked black asphalt. High ISO digital noise, low-light motion blur, authentic rainy night dashcam aesthetic.
   > 
 * G2.2 (Đêm mưa phùn, người đẩy xe hàng rong):
   > Dashcam footage at night on a damp Vietnamese urban avenue during light drizzle. Colorful neon shop signs and yellow streetlights reflect on puddles across the street. A street vendor wearing a conical hat (nón lá) pushes a heavily loaded metal food cart slowly across the road, silhouetted and backlit by the car's headlights. Wet lens bokeh, slight motion blur, realistic low-light dashcam recording.
   > 
 * G2.3 (Đêm mưa tại ngã tư đông xe máy):
   > POV dashcam view on a rainy night in Ho Chi Minh City approaching a busy intersection. Blurred streetlights and traffic signals through rain-speckled glass. A pedestrian holding a dark umbrella crosses hurriedly amidst dozens of commuters on motorbikes wearing colorful plastic rain ponchos. Heavy wet road reflections, headlight flare, grainy night-vision sensor artifacts, unpolished documentary style.
   > 
 * G2.4 (Đêm khuya sau mưa, người mặc đồ đen sang đường bất ngờ):
   > Low-light dashcam capture at midnight on a poorly lit Vietnamese street right after rain. Dark wet pavement with sparse puddles. A person dressed completely in dark clothing steps suddenly into the road, abruptly illuminated by the harsh white beam of the car's headlights against a pitch-black background. Extreme contrast, blown-out highlights on the pedestrian, heavy digital sensor noise, wide-angle lens.
   > 
  - **G3:** Ngõ hẹp ban ngày, có người đi bộ và xe đỗ.
 * G3.1 (Ngõ hẹp điển hình, ô tô đỗ lấn chiếm một bên):
   > Dashcam photo inside a very narrow Vietnamese alleyway (hẻm) during bright daytime. Two sedans are parked tightly along the left wall, reducing the path to a single narrow lane. Several local pedestrians are walking directly in the middle of the lane with their backs to the camera. Classic Vietnamese architecture with narrow tube houses, tangled overhead black power cables, small metal signs. Tight claustrophobic perspective, wide-angle lens distortion, natural colors.
   > 
 * G3.2 (Ngõ khu dân cư buổi sáng, xe máy dựng kín hai bên):
   > Front dashcam footage moving slowly through a cramped residential alley in Hanoi in the morning light. Rows of motorbikes and scooters are parked densely on both sides of the narrow concrete path. Residents are walking, carrying groceries, and standing near doorways, leaving barely enough room for a car to pass. High visual clutter, dappled sunlight through overhanging balconies, authentic dashcam resolution.
   > 
 * G3.3 (Hẻm nhỏ buổi trưa, xe tải nhỏ giao hàng chắn tầm nhìn):
   > Dashcam capture on a narrow Vietnamese side street under harsh midday sun. A small white box delivery truck is parked half on the narrow curb, blocking half the road and creating a blind spot. Pedestrians are squeezing past the parked truck right into the car's path. Strong high-contrast shadows, concrete utility poles covered in flyers, realistic street photography aesthetic.
   > 
 * G3.4 (Ngõ chợ cóc ban ngày, người đi bộ và xe máy đan xen):
   > Dashcam frame in a bustling Vietnamese local street market alley during daytime. Shoppers walking on foot carrying plastic bags are mixed tightly with slow-moving scooters and bicycles. Parked cars, makeshift colorful market umbrellas, tarps, and plastic stools crowd the edges of the narrow road. Chaotic high-density environment, slight motion blur, raw unedited dashcam look.
   >
  - **G4:** Đường có sương mù hoặc ngược sáng, có xe và người đi bộ.
 * G4.1 (Sương mù dày đặc buổi sáng sớm):
   > Dashcam photo on a Vietnamese suburban highway enveloped in thick, dense morning fog, visibility under 30 meters. A large passenger bus and two cars ahead appear as faint grey silhouettes with dimly glowing red taillights. A pedestrian in a jacket is walking dangerously close to the lane on the narrow asphalt shoulder. Muted desaturated colors, low contrast, misty atmosphere, realistic dashcam footage.
   > 
 * G4.2 (Ngược sáng hoàng hôn chói mắt trực diện):
   > POV dashcam footage driving west on a Vietnamese road facing directly into a low, blinding setting sun. Intense golden-white lens flare and severe glare wash out the upper half of the frame. Dark underexposed silhouettes of cars ahead and a pedestrian crossing the road are barely visible against the bright road reflection. Blown-out highlights, crushed shadows, authentic dashcam exposure limitation.
   > 
 * G4.3 (Ngược sáng bình minh kèm sương nhẹ):
   > Dashcam capture at early sunrise in Vietnam, bright morning sunbeams shining directly into the windshield camera lens. Hazy morning mist scatters the bright light, severely obscuring the view of several motorbikes and a person standing near the roadside curb. Chromatic aberration, lens flare streaks, realistic low dynamic range of an in-car camera.
   > 
 * G4.4 (Sương mù vùng cao hoặc ngoại ô tầm nhìn dưới 20m):
   > Wide-angle dashcam view on a misty Vietnamese provincial road in heavy fog, visibility limited to 15 meters. Blurred yellow headlights of an oncoming vehicle pierce through the white mist. A person is standing near a parked cargo truck on the damp roadside shoulder. Wet asphalt, cold grey color palette, grainy low-contrast sensor output.
   > 
  - **G5:** Đường phố đông đúc giờ cao điểm, có xe buýt, ô tô và người đi bộ.
 * G5.1 (Giờ tan tầm chiều tối, kẹt xe dày đặc):
   > Dashcam photo in the middle of a severely congested Vietnamese city street during evening rush hour. Bumper-to-bumper cars, a large green public bus, and hundreds of motorbikes and scooters weaving tightly between every small gap. Glowing red brake lights and headlights everywhere, urban chaos, tall buildings and Vietnamese billboards in the background. Wide-angle perspective, realistic dashcam colors.
   > 
 * G5.2 (Giờ cao điểm buổi sáng tại ngã tư lớn):
   > Front dashcam footage at a crowded major intersection in Hanoi during morning rush hour. City buses, taxis, and a dense swarm of commuters on scooters wearing helmets and jackets. Several pedestrians are weaving carefully between stopped vehicles to cross the street. Overcast morning sky, exhaust haze, authentic urban traffic density, unedited dashcam frame.
   > 
 * G5.3 (Tan tầm trước cổng khu công nghiệp/trường học):
   > Dashcam capture during chaotic rush hour outside a large Vietnamese factory gate in the late afternoon. Hundreds of workers in uniforms walking along the edge of the road, charter buses pulling over to pick up passengers, and dense motorbike traffic flowing past. Dust in the air, slight motion blur on moving vehicles, real.
 * G5.4 (Ùn tắc giao thông tại khu vực chợ dân sinh vào giờ cao điểm): 
   > Front dashcam footage of an extremely congested Vietnamese urban street during late afternoon rush hour near a large traditional wet market. Hundreds of motorbikes and scooters packed tightly together, cars and delivery trucks struggling to move through narrow gaps. Street vendors with temporary stalls extending onto the sidewalks, pedestrians carrying shopping bags crossing between stationary vehicles, and motorbikes stopping unexpectedly to pick up passengers or goods. A few vehicles are attempting to turn into small market alleys, creating additional bottlenecks. Colorful Vietnamese market signs, roadside shops, tangled traffic, dense mixed vehicle interactions, realistic urban environment, wide-angle perspective, authentic unedited dashcam frame.
   >

- **Số ảnh:** Hiện có 20 ảnh, 4 ảnh mỗi nhóm (G1–G5). Tổng số ảnh đã tạo ban đầu và không có số ảnh bị loại bỏ.
- **Lỗi thường gặp:** Ảnh đêm có đèn xe và mặt đường phản chiếu gây lóa; sương mù/ngược sáng làm người hoặc xe khó nhìn. Một số cảnh đông/ngõ hẹp có đối tượng nhỏ hoặc bị che khuất.
- **So với ảnh CARLA:** Ảnh AI đa dạng bối cảnh đường phố Việt Nam và góc nhìn camera trên xe hơn; có các tình huống ban đêm mưa, ngõ hẹp, sương mù/ngược sáng và giờ cao điểm. Trong bộ CARLA đã review, xe buýt thường được chụp ngang, mưa khó nhận ra và người đi bộ chưa phải lúc nào cũng thể hiện rõ hành động băng qua. Ngược lại, CARLA có kịch bản mô phỏng và nhãn có kiểm soát hơn; ảnh AI không bảo đảm chính xác vị trí/lớp của vật thể, chất lượng và mức độ bám prompt thay đổi giữa ảnh, nên cần rà ảnh và gán box thủ công trước khi sử dụng.

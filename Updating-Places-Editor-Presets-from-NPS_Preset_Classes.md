Updating Places Editor presets from the [NPS_Preset_Classes](https://docs.google.com/spreadsheets/d/1XFqkmIYMEp73q9flgNto9QJim6N5hbacgkUAgdf0rhE/edit#gid=0) spreadsheet. Changes should be reflected in Editor in only a few minutes after pushing to Github.

Code blocks between steps are included simply as examples for reference.

**Step-by-step:**

- `~/dev/places-data (gh-pages) ▶ git pull`
- `~/dev/places-data (gh-pages) ▶ cd tools/`
- `~/dev/places-data/tools (gh-pages) ▶ rm -r ../data/presets`
- Download presets as `.csv` from spreadsheet, rename `original.csv` and replace file in `tools` directory
- `~/dev/places-data/tools (gh-pages) ▶ node buildFromCSV.js`

```
Saved land_recreation/trail/trailhead.json
Saved service/support/ranger_station.json
Saved service/parking/parking_lot.json
Saved accommodation/restroom/restroom.json
Saved locality/region/park_district.json
Saved land_recreation/camping/campground.json
Saved service/entrance/entrance_station.json
Saved information/visitor_center/visitor_center.json
Saved building/building/building_footprint.json
Saved road/minor/unknown_road.json
Saved parking/parking/parking_lot.json
Saved road/highway/highway.json
Saved road/primary/primary_road.json
Saved road/secondary/secondary_road.json
Saved road/minor/minor_road.json
Saved road/minor/residential_road.json
Saved road/service/access_road.json
Saved road/service/parking_aisle.json
Saved building/commercial/headquarters.json
Saved road/minor/private_road.json
Saved building/residential/lodge.json
Saved trail/non-motorized/trail.json
Saved building/residential/lodging.json
Saved building/commercial/office.json
Saved trail/motorized/motorized_trail.json
Saved building/historic/historic_building.json
Saved trail/non-motorized/pedestrian_path.json
Saved trail/non-motorized/sidewalk.json
Saved land_recreation/camping/campsite.json
Saved trail/non-motorized/steps.json
Saved land_recreation/picnic/picnic_area.json
Saved land_recreation/camping/rv_campground.json
Saved land_recreation/picnic/picnic_table.json
Saved land_recreation/trail/self_guiding_trail.json
Saved information/information/information.json
Saved service/food/food_service.json
Saved service/shopping/store.json
Saved service/fuel/gas_station.json
Saved service/telephone/telephone.json
Saved service/water/potable_water.json
Saved service/waste/litter_receptacle.json
Saved water_recreation/access/boat_launch.json
Saved water_recreation/fishing/fishing.json
Saved water_recreation/boat/marina.json
Saved accessibility/wheelchair_accessible/wheelchair_accessible.json
Saved barrier/fence/fence.json
Saved barrier/gate/gate.json
Saved accommodation/floating_restroom/floating_restroom.json
Saved building/commercial/administrative_office.json
Saved building/residential/apartments.json
Saved building/agricultural/barn.json
Saved building/building/building_under_construction.json
Saved building/building/building.json
Saved building/building/bunker.json
Saved building/cabin/cabin.json
Saved building/place_of_worship/cathedral.json
Saved building/place_of_worship/chapel.json
Saved building/place_of_worship/church.json
Saved building/commercial/commercial_building.json
Saved building/residential/detached_home.json
Saved building/residential/dormitory.json
Saved building/entrance/entrance_%2f_exit.json
Saved building/education/education_center.json
Saved building/storage/garage.json
Saved building/shelter/gazebo.json
Saved building/agricultural/greenhouse.json
Saved building/historic/historic_cabin.json
Saved building/residential/house.json
Saved building/shelter/hut.json
Saved building/commercial/industrial_building.json
Saved building/shelter/pavilion.json
Saved building/building/public_building.json
Saved building/residential/residential_building.json
Saved building/commercial/retail_building.json
Saved building/residential/row_house.json
Saved building/education/school_building.json
Saved building/storage/shed.json
Saved building/shelter/shelter.json
Saved building/agricultural/stable.json
Saved building/residential/static_mobile_home.json
Saved building/education/university_building.json
Saved building/storage/warehouse.json
Saved building/shelter/weather_shelter.json
Saved historic/battlefield/battlefield.json
Saved historic/marker/battlefield_marker.json
Saved historic/cannon/cannon.json
Saved historic/marker/historic_marker.json
Saved historic/ruin/historic_ruins.json
Saved historic/ship/historic_ship.json
Saved historic/site/historic_site.json
Saved historic/monument/memorial.json
Saved historic/monument/monument.json
Saved historic/wreck/wreck.json
Saved information/information/brochure_box.json
Saved information/sign/directional_sign.json
Saved information/sign/gateway_sign.json
Saved information/information/information_board.json
Saved information/information/information_map.json
Saved information/information/interpretive_exhibit.json
Saved information/sign/mile_marker.json
Saved information/sign/regulatory_sign.json
Saved information/sign/trail_marker.json
Saved information/sign/trail_sign.json
Saved land_recreation/all-terrain_vehicle/all-terrain_vehicle_trail.json
Saved land_recreation/bicycle/bicycle_trail.json
Saved land_recreation/bicycle/bike_rack.json
Saved land_recreation/camping/campfire_ring.json
Saved land_recreation/climbing/canyoneering_route.json
Saved land_recreation/climbing/climbing_route.json
Saved land_recreation/food/food_box_%2f_food_cache.json
Saved land_recreation/camping/dump_station.json
Saved land_recreation/all-terrain_vehicle/four-wheel_drive_trail.json
Saved land_recreation/golf/golf_course.json
Saved land_recreation/picnic/grill.json
Saved land_recreation/camping/horse_camp.json
Saved land_recreation/horse/horseback_riding.json
Saved land_recreation/motorcycle/motorcycle_trail.json
Saved land_recreation/trail/motorized_trail.json
Saved land_recreation/trail/non-motorized_trail.json
Saved land_recreation/playground/playground.json
Saved land_recreation/camping/primitive_camping.json
Saved land_recreation/trail/steps.json
Saved land_recreation/trail/trail_register.json
Saved locality/region/populated_place.json
Saved miscellaneous/bench/bench.json
Saved miscellaneous/canal/canal.json
Saved miscellaneous/cemetery/cemetery_%2f_graveyard.json
Saved miscellaneous/dam/dam.json
Saved miscellaneous/levee/dyke_(levee).json
Saved miscellaneous/fence/fence.json
Saved miscellaneous/flag_pole/flag_pole.json
Saved miscellaneous/structure/fortification.json
Saved miscellaneous/garden/garden.json
Saved miscellaneous/gate/gate.json
Saved miscellaneous/cemetery/grave.json
Saved miscellaneous/mine/historic_mine.json
Saved miscellaneous/lock/lock.json
Saved miscellaneous/military_area/military_area.json
Saved miscellaneous/museum/museum.json
Saved miscellaneous/oil_well/oilfield.json
Saved miscellaneous/view/overlook.json
Saved miscellaneous/point_of_interest/point_of_interest.json
Saved miscellaneous/mine/quarry_(mine).json
Saved miscellaneous/reserve/reserve.json
Saved miscellaneous/reservoir/reservoir.json
Saved miscellaneous/mine/shaft_(mine).json
Saved miscellaneous/art/sculpture.json
Saved miscellaneous/structure/tower.json
Saved miscellaneous/view/viewpoint.json
Saved miscellaneous/structure/windmill.json
Saved natural_feature/rock_formation/arch.json
Saved natural_feature/arroyo/arroyo.json
Saved natural_feature/basin/basin.json
Saved natural_feature/bay/bay.json
Saved natural_feature/beach/beach.json
Saved natural_feature/cape/cape.json
Saved natural_feature/cave/cave_entrance.json
Saved natural_feature/cliff/cliff.json
Saved natural_feature/dune/dune.json
Saved natural_feature/forest/forest.json
Saved natural_feature/geyser/geyser.json
Saved natural_feature/glacier/glacier.json
Saved natural_feature/grassland/grassland_(plain).json
Saved natural_feature/harbor/harbor.json
Saved natural_feature/rock_formation/hoodoo.json
Saved natural_feature/island/island.json
Saved natural_feature/isthmus/isthmus.json
Saved natural_feature/peak/knoll.json
Saved natural_feature/lake/lake.json
Saved natural_feature/lava/lava.json
Saved natural_feature/pass/mountain_pass_(saddle_%2f_gap).json
Saved natural_feature/peak/peak.json
Saved natural_feature/rock_formation/natural_bridge.json
Saved natural_feature/plateau/plateau.json
Saved natural_feature/prairie/prairie.json
Saved natural_feature/rapids/rapids.json
Saved natural_feature/reef/reef_(bar).json
Saved natural_feature/ridge/ridge.json
Saved natural_feature/rock_formation/rock_formation.json
Saved natural_feature/sea/sea.json
Saved natural_feature/shoal/shoal_(bar).json
Saved natural_feature/spring/spring.json
Saved natural_feature/strait/strait_(channel).json
Saved natural_feature/stream/stream.json
Saved natural_feature/swamp/swamp.json
Saved natural_feature/tree/tree.json
Saved natural_feature/valley/valley.json
Saved natural_feature/volcano/volcano_(crater).json
Saved natural_feature/waterfall/waterfall.json
Saved natural_feature/wetland/wetland.json
Saved natural_feature/forest/woods.json
Saved road/four-wheel_drive/four-wheel_drive_road.json
Saved road/highway/highway_link.json
Saved road/minor/pedestrian_street.json
Saved road/primary/primary_link.json
Saved road/minor/road.json
Saved road/secondary/secondary_link.json
Saved road/tertiary/tertiary_link.json
Saved road/tertiary/tertiary_road.json
Saved road_feature/bridge/bridge.json
Saved road_feature/control/traffic_signals.json
Saved road_feature/tunnel/tunnel.json
Saved road_feature/no-outlet/turning_circle.json
Saved service/airport/airport.json
Saved service/airport/airstrip.json
Saved service/theater/amphitheater.json
Saved service/bank/atm.json
Saved service/bus/bus_stop_%2f_shuttle_stop.json
Saved service/waste/dumpster.json
Saved service/parking/electric_vehicle_parking.json
Saved service/support/emergency_telephone.json
Saved service/entrance/fee_booth.json
Saved service/ferry/ferry_terminal.json
Saved service/support/fire_station.json
Saved service/support/first_aid_station.json
Saved service/water/fountain.json
Saved service/support/hospital.json
Saved service/airport/landing_strip.json
Saved service/laundry/laundry.json
Saved service/post/mailbox.json
Saved service/rail/metro_stop_%2f_subway_entrance.json
Saved service/support/patrol_cabin.json
Saved service/support/police.json
Saved service/post/post_office.json
Saved service/water/radiator_water.json
Saved service/waste/recycling.json
Saved service/parking/roadside_pullout.json
Saved service/showers/showers.json
Saved service/rail/train_station.json
Saved service/water/water_well.json
Saved service/internet/wi-fi.json
Saved trail/motorized/all-terrain_vehicle_trail.json
Saved trail/non-motorized/backcountry_ski_trail.json
Saved trail/non-motorized/bicycle_trail.json
Saved trail/non-motorized/canyoneering_route.json
Saved trail/non-motorized/climbing_route.json
Saved trail/non-motorized/cross-country_ski_trail.json
Saved trail/non-motorized/dog_sled_trail.json
Saved trail/non-motorized/downhill_ski_trail.json
Saved trail/water/ferry_route.json
Saved trail/non-motorized/horseback_riding_trail.json
Saved trail/motorized/four-wheel_drive_trail.json
Saved trail/motorized/motorcycle_trail.json
Saved trail/water/motorized_watercraft_trail.json
Saved trail/water/non-motorized_watercraft_trail.json
Saved trail/motorized/snowmobile_trail.json
Saved trail/non-motorized/snowshoe_trail.json
Saved water_recreation/boat/anchorage.json
Saved water_recreation/boat/buoy.json
Saved water_recreation/access/canoe_%2f_kayak_access.json
Saved water_recreation/fishing/fish_cleaning.json
Saved water_recreation/fishing/fish_hatchery.json
Saved water_recreation/lighthouse/lighthouse.json
Saved water_recreation/boat/mooring.json
Saved water_recreation/boat/sailing.json
Saved water_recreation/scuba/scuba_diving.json
Saved water_recreation/swimming/swimming_area.json
Saved water_recreation/windsurfing/windsurfing_area.json
Saved water_recreation/boat/zebra_mussel_decontamination_station.json
Saved winter_recreation/downing_skiing/backcountry_ski_trail.json
Saved winter_recreation/cross-country_skiing/cross-country_ski_trail.json
Saved winter_recreation/dog_sled/dog_sled_trail.json
Saved winter_recreation/downing_skiing/downhill_ski_trail.json
Saved winter_recreation/ice_skating/ice_rink.json
Saved winter_recreation/sled/sledding.json
Saved winter_recreation/snowmobile/snowmobile_trail.json
Saved winter_recreation/snowshoe/snowshoe_trail.json
```

- `~/dev/places-data/tools (gh-pages) ▶ git status`

```
#	modified:   ../data/presets/building/commercial/headquarters.json
#	modified:   ../data/presets/building/commercial/office.json
#	modified:   ../data/presets/building/historic/historic_building.json
#	modified:   ../data/presets/building/residential/lodge.json
#	modified:   ../data/presets/building/residential/lodging.json
#	modified:   ../data/presets/information/information/information.json
#	modified:   ../data/presets/land_recreation/camping/campsite.json
#	modified:   ../data/presets/land_recreation/camping/rv_campground.json
#	modified:   ../data/presets/land_recreation/picnic/picnic_area.json
#	modified:   ../data/presets/land_recreation/picnic/picnic_table.json
#	modified:   ../data/presets/land_recreation/trail/self_guiding_trail.json
#	modified:   ../data/presets/road/highway/highway.json
#	modified:   ../data/presets/road/highway/highway_link.json
#	modified:   ../data/presets/service/food/food_service.json
#	modified:   ../data/presets/service/fuel/gas_station.json
#	modified:   ../data/presets/service/shopping/store.json
#	modified:   ../data/presets/service/telephone/telephone.json
#	modified:   ../data/presets/service/waste/litter_receptacle.json
#	modified:   ../data/presets/service/water/potable_water.json
#	modified:   ../data/presets/water_recreation/access/boat_launch.json
#	modified:   ../data/presets/water_recreation/boat/marina.json
#	modified:   ../data/presets/water_recreation/fishing/fishing.json
#	modified:   original.csv
```

- `~/dev/places-data/tools (gh-pages) ▶ git diff ../data/presets/building/commercial/headquarters.json`

```
diff --git a/data/presets/building/commercial/headquarters.json b/data/presets/building/commercial/headquarters.json
index 9e29906..26659f2 100644
--- a/data/presets/building/commercial/headquarters.json
+++ b/data/presets/building/commercial/headquarters.json
@@ -14,7 +14,7 @@
   "icon": "commercial",
   "maki": "maki",
   "layerIndex": 70,
-  "defaultOrder": 9,
+  "defaultOrder": 1,
   "matchScore": 1,
   "inCarto": true,
   "inGuide": true,
```

- `~/dev/places-data/tools (gh-pages) ▶ git add ../data/presets/`
- `~/dev/places-data/tools (gh-pages) ▶ git commit -m 'changed point defaultOrder'`
- `~/dev/places-data/tools (gh-pages) ▶ git push`
- `~/dev/places-data/tools (gh-pages) ▶ node compileId.js > ../npmapPresets.js`
- `~/dev/places-data/tools (gh-pages) ▶ git status`

```
#	modified:   ../npmapPresets.js
#	modified:   original.csv
```

- `~/dev/places-data/tools (gh-pages) ▶ git add ../npmapPresets.js`
- `~/dev/places-data/tools (gh-pages) ▶ git add original.csv`
- `~/dev/places-data/tools (gh-pages) ▶ git commit -m 'changed point defaultOrder'`
- `~/dev/places-data/tools (gh-pages) ▶ git push`

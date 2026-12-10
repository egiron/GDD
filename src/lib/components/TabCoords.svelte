<script lang="ts">
    
    import { t } from '$lib/assets/i18n.js';
    import { onMount } from 'svelte';
    import { Input } from "$lib/components/ui/input/index.js";
	import * as NativeSelect from "$lib/components/ui/native-select/index.js";
    import { Button } from "$lib/components/ui/button/index.js";
    import { Spinner } from "$lib/components/ui/spinner/index.js";
    import { get_era5_raw } from '$lib/era5Service.svelte';
    
    // Import CIMMYT Nursery locations
    import cimmytData from '$lib/assets/cimmyt_data.json';

    // In this locale "," is the decimal separator and "." is the group separator
	// const locale = 'es-CO'
	// const numDecimals = 5;
	// const formatter = new Intl.NumberFormat(locale, {maximumFractionDigits: numDecimals});

	// import { getContext } from 'svelte';
    // let Latitude = $state(10);
    // let Longitude = $state(10);
    // let { Latitude, Longitude } = $props();

    const props = $props<{
        Latitude?: number;
        Longitude?: number;
        startDateString?: string;
        endDateString?: string;
        onLatitudeChange?: (value: number) => void;
        onLongitudeChange?: (value: number) => void;
        onNurserySiteChange?: (value: string) => void;
        showCoordsList?:boolean;
        selectedCrop?:string;
        selectedNurserySite?:string;
    }>();

    // const localLatitude = getContext('localLatitude');
    // const localLongitude = getContext('localLongitude');
    // parseNumber('es-CO',props.Latitude)
    let MAX_COUNT_YEAR = 2;
    let localLatitude = $derived(props.Latitude ?? 3.5); //Math.round(props.Latitude)
    let localLongitude = $derived(props.Longitude ?? -76.5);
    let localStartDate = $derived(props.startDateString ?? '');
    let localEndDate = $derived(props.endDateString ?? '');
    let localshowCoordsList = $derived(props.showCoordsList ?? false);
    // let localselectedCrop = $derived(props.selectedCrop ?? '');
    let localNurserySite = $derived(props.selectedNurserySite ?? '');

    let errorMessage = $state('');
    let files = $state<FileList>();
    let parsedData = $state();
    let colheaders = $state<ArrayLike<unknown>>();
    let processingMsg = $state(false);

    function updateSettings() {
        // Send values back to parent
        props.onLatitudeChange?.(localLatitude);
        props.onLongitudeChange?.(localLongitude);
        props.onNurserySiteChange?.(localNurserySite);
    }

    
    function process_CIMMYT_sites(){
        // Get a list of coords 
        if (cimmytData && cimmytData.length>0){
            // console.log(cimmytData.flat());
            // Ascending order (lowest to highest)
            // cimmytData.sort((a, b) => a.Loc_no - b.Loc_no);
            // Ascending alphabetical order (A to Z)
            cimmytData.sort((a, b) => a.Loc_desc.localeCompare(b.Loc_desc));
            // cimmytData.reverse();
            // localshowCoordsList = true
        }
        // cimmytData.filter()
        
    }
    let selectedSite = $state('');
    function handleNurserySiteChange(event:any) {
		// console.log(`Site changed to: ${event.target.value}`);
        const result = cimmytData.find(item => item.Loc_no === parseInt(event.target.value)); //for better performance.
        // console.log('Crop changed to:',result);
        localLatitude = result?.Lat;
        localLongitude = result?.Long;
        localNurserySite = result?.Loc_no;
        updateSettings();
    }

    onMount(() => {
        // Load list of coordinates
        process_CIMMYT_sites();
    return () => {
        //   if (eventSource) eventSource.close();
        };
    });

    // async function getERA5Data(lat:number, lng:number, units="C", startDate:any, endDate:any){
    //     const era5data = await era5_getData(lat, lng, units, startDate, endDate);
    //     if (era5data){
    //         console.log(era5data);
    //     }
    // }

    // Process list of coords
    async function handleFileUpload(event:Event) {
        const file = event.target?.files[0];
        if (!file) return;
        await parseCSV(file);
    }
    async function parseCSV(file: File) {
        errorMessage = "";
        const reader = new FileReader();
        reader.onload = async function (e) {
        try {
            const text = e.target?.result;
            parsedData = await processRawText(text);
            // console.log(parsedData);
        } catch (err) {
            errorMessage = "Failed to parse CSV: " + err.message;
        }
        };
        reader.readAsText(file);
    }
    async function processRawText(text:string) {
        // Split text into individual lines, handling both Windows (\r\n) and Unix (\n) line endings
        const lines = text.split(/\r?\n/);
        // Filter out any trailing empty lines
        const validLines = lines.filter(line => line.trim() !== "");
        if (validLines.length === 0) return [];
        // Extract headers from the first row and clean up whitespaces
        const headers = validLines[0].split(',').map(header => header.trim());
        colheaders = headers;
        // Map the remaining rows into objects
        return validLines.slice(1).map(row => {
        const values = row.split(',');
        const obj = {};
        headers.forEach((header, index:number) => {
            // Map header to value (fallback to empty string if row is shorter than header length)
            obj[header] = values[index] ? values[index].trim() : "";
        });
        
        return obj;
        });
    }

    async function applyListOfCoords(){
        processingMsg = true;
        const result = await processCoordsFile();
        if (result){
            processingMsg = false;
        } else {
            processingMsg = false;
            errorMessage = 'Problem processing weather data...';
        }
    }

    async function fetchAllICoords(parsedData, localStartDate, localEndDate) {
        // .map returns an array of Promises; Promise.all resolves them in parallel
        return Promise.all(
            parsedData.map(async (e:any, index:number) => {
                const lat = parseFloat(e["latitude"]) || null;
                const lon = parseFloat(e["longitude"]) || null;
                if (lat!==null && lat!==lon ){
                    // const res = await fetch(`https://typicode.com{id}`);
                    // return res.json();
                    const res = await get_era5_raw(lat, lon, 'C', localStartDate, localEndDate);
                    // console.log("Results using zarrita API:", results);
                    if (res && res.length>0){
                        // console.log("Results API:", res);
                        return { "lat":lat,  "lon":lon, "data": res };
                    }
                    return {"lat":lat,  "lon":lon, "data": {}}
                }
            })
        );
    }

  
    async function processCoordsFile(){
        // console.log("processCoordsFile ->",parsedData);
        let result = false;
        // let coords = [];
        // let pnts_era5dataset = [];
        // let lats = [];
        // let lons = [];
        // if (parsedData && parsedData?.length>0){
        //     lats = parsedData.map((e:any, index:number) => {
        //         const lat = parseFloat(e["latitude"]) || null;
        //         return lat
        //     });
        //     lons = parsedData.map((e:any, index:number) => {
        //         const lon = parseFloat(e["longitude"]) || null;
        //         return lon
        //     });
        // }

        // Filter parsedData between dates
        // console.log("localStartDate ->", localStartDate, "localEndDate ->", localEndDate);
        // const startDate = new Date(localStartDate).getTime();
        let startYr = new Date(localStartDate).getFullYear();
        let endYr = new Date(localEndDate).getFullYear();
        if (startYr === endYr){
            startYr = startYr - MAX_COUNT_YEAR;
        } else if ((endYr - startYr)===1){
            startYr = startYr - 1;
        } else if ((endYr - startYr)>=MAX_COUNT_YEAR){
            startYr = endYr - MAX_COUNT_YEAR;
        }
        // console.log("startYr ->", startYr, "endYr ->", endYr);
        let startDate = startYr+"-01-01";
        let endDate = endYr+"-12-31";
        // Process each pair of coordinates in parallel
        if (parsedData && parsedData?.length>0){
            try {
                let itemsPromise = await fetchAllICoords(parsedData, startDate, endDate);
                // console.log("itemsPromise ->", itemsPromise);
                exportDataPointsToCsv(itemsPromise, startYr, endYr);
                result = true;
            } catch (error) {
                errorMessage = $t("app.failmsg"); //'Failed to connect to backend.';
                console.error(error);
            }
        }

        // Process each pair of coordinates
        // if (parsedData && parsedData?.length>0){
        //     parsedData.map(async (e:any, index:number) => {
        //         const lat = parseFloat(e["latitude"]) || null;
        //         const lon = parseFloat(e["longitude"]) || null;
        //         if (lat!==null && lat!==lon ){
        //             console.log("Pair of Coords:", lat, lon);
        //             coords.push({"lat":lat, "lon":lon});

        //             try {
        //                 // const res = await getERA5Data(lat, lon, units, localStartDate, localEndDate);
        //                 // const res = await era5_getData(lat, lon, units, localStartDate, localEndDate, gddThreshold, maxTemperatureThreshold);
        //                 const res = await get_era5_raw(lat, lon, 'C', localStartDate, localEndDate);
                    
        //                 // console.log("Results using zarrita API:", results);
        //                 if (res && res.length>0){
        //                     console.log("Results using zarrita API:", res);
        //                     pnts_era5dataset.push({
        //                         "lat":lat, 
        //                         "lon":lon,
        //                         "data": res
        //                     });
        //                 }
                        
        //             } catch (error) {
        //                 errorMessage = $t("app.failmsg"); //'Failed to connect to backend.';
        //                 console.error(error);
        //             }
                    
        //         }
        //         // return lat
        //     });

        //     // Update last point 
        //     localLatitude = coords[0]["lat"];
        //     localLongitude = coords[0]["lon"];
        //     localNurserySite = '';
        //     updateSettings();
            
        //     result = true;
        //     console.log("pnts_era5dataset ->", pnts_era5dataset);
        //     return await pnts_era5dataset
        // }

        
        // const filteredDates = parsedData.filter((d, index) => {
        //     const t = new Date(d[colDate]).getTime();
        //     return t >= startDate && t <= endDate;
        // }); 
        // console.log(filteredDates);
        // dates = filteredDates.map((e, index) => {
        //   const ts = new Date(e[colDate]);
        //   let f_ts = new Date(ts.getTime() - ts.getTimezoneOffset() * 60000).toISOString().split('T')[0]
        //   f_ts = f_ts || '';
        //   return f_ts; //(ts.getTime() >= startDate && ts.getTime() <= endDate) ? f_ts : ''
        // });
        
        

        // let dataForGDD = {
        //     "dates": dates, 
        //     "Lat":lats, 
        //     "Lng":lons, 
        // }
        return result
    }

    function exportDataPointsToCsv(data:any, startYr:number, endYr:number) {
        if (data.length === 0) return;
        // console.log("data ->", data);
        const headers = Object.keys(data[0].data[0]);
        // console.log("headers ->", headers);
        // Map rows to comma-separated strings
        // let rows: any[] = [];
        const rows = data.map((obj:any) => {
            // console.log("obj ->", obj, obj.data);
            const lat = obj["lat"];
            const lon = obj["lon"];
            return obj.data.map((w:any) => {
                let rdata = headers.map(header => {
                    let val = w[header] === null || w[header] === undefined ? '' : w[header];
                    // Escape double quotes and wrap strings containing commas or quotes in quotes
                    // val = String(val).replace(/"/g, '""');
                    val = String(val).replace(/"/g, '');
                    return `${val}`;
                });
                rdata.push(lat);
                rdata.push(lon);
                return rdata.join(',')
            });
        });

        // Flattens one level deep
        const rows_flattened = rows.flat();
        // console.log("rows ->", rows);
        // Combine headers and rows with newlines
        headers.push("Lat");
        headers.push("Lng");
        const csvContent = [headers.join(','), ...rows_flattened].join('\n');
        // console.log("csvContent ->", csvContent);
        // Create a Blob and trigger download
        const blob = new Blob([csvContent], { type: 'text/csv;charset=utf-8;' });
        const url = URL.createObjectURL(blob);
        
        const link = document.createElement('a');
        link.setAttribute('href', url);
        // link.setAttribute('download', `weatherPnt_data_${latitude}_${longitude}.csv`);
        const fname = files ? files[0]?.name : '';
        link.setAttribute('download', `${fname}_weatherPnts_data_${startYr}_${endYr}.csv`);
        document.body.appendChild(link);
        link.click();
        document.body.removeChild(link);
        URL.revokeObjectURL(url);

    }

</script>

<div class="setting-group">
    <p class="text-[0.8rem] ">
        {$t("settings.geographic_coordinates")} (<span class="text-[0.65rem] text-gray-400 italic">{$t("settings.geographic_coordinates_units")}</span>)
    </p>
    <div class="border border-gray-300 p-2 rounded-[5px]">
        <div class="flex gap-x-4 justify-content">
            <label>
                {$t("settings.latitude")}<!-- Latitude -->
                <!-- <input type="number" bind:value={localLatitude} min="-90" max="90" step="0.005" onchange={updateSettings}
                class="coords [appearance:textfield] [&::-webkit-outer-spin-button]:appearance-none [&::-webkit-inner-spin-button]:appearance-none"
                > -->
                <Input type="number" placeholder="Latitude" 
                    bind:value={localLatitude} min="-90" max="90" step="0.005" onchange={updateSettings}
                    class="max-w-xs [appearance:textfield] [&::-webkit-inner-spin-button]:appearance-none [&::-webkit-outer-spin-button]:appearance-none"
                />
            </label>
            <label>
                {$t("settings.longitude")}<!-- Longitude -->
                <!-- <input type="number" bind:value={localLongitude} min="-180" max="180" step="0.005" onchange={updateSettings}
                class="coords [appearance:textfield] [&::-webkit-outer-spin-button]:appearance-none [&::-webkit-inner-spin-button]:appearance-none"
                > -->
                <Input type="number"  placeholder="Longitude" 
                    bind:value={localLongitude} min="-180" max="180" step="0.005" onchange={updateSettings}
                    class="max-w-xs [appearance:textfield] [&::-webkit-inner-spin-button]:appearance-none [&::-webkit-outer-spin-button]:appearance-none"
                />
            </label>
        </div>

        {#if localshowCoordsList}
            <div>
                <label for="coordslst">{$t("settings.cimmyt_nursery_sites")}</label>
                <!-- <select id="nurserysites" bind:value={localNurserySite} onchange={handleNurserySiteChange} class="nurserysites">
                    {#each cimmytData as site}
                        <option value={site.Loc_no}>{site.Loc_desc}</option>
                    {/each}
                </select> -->
                <NativeSelect.Root aria-label="Choose a nursery site" id="nurserysites" bind:value={localNurserySite} onchange={handleNurserySiteChange}>
                    {#each cimmytData as site (site.Loc_no)} 
                        <NativeSelect.Option value={site.Loc_no}>{site.Loc_desc}</NativeSelect.Option>
                    {/each}
                </NativeSelect.Root>
            </div>
        <!-- {:else}
            <p class="text-[0.75rem] text-red-500">Estimating the coordinates at your current location...</p> -->
        {/if}

        <!-- List of Coords -->
        <div class="pt-3">
            <label class="text-[0.85rem] text-gray-500 dark:text-white-500" for="uploadcoordfile">{$t("uploadCoordFile.label")}:</label>
            <div class="text-[0.75rem] text-gray-500 dark:text-white-500">
                <p class="">{$t("uploadCoordFile.label_example_file")}:</p>
                <p class="italic">latitude,longitude</p>
                <p class="italic">3.5, -76.5</p>
                <p class="italic">27.382, -110.031</p>
                <p class="italic">23.583, 72.751</p>
            </div>
            <label class="upload-btn">
                <!-- Select CSV File -->
                {$t("uploadCoordFile.label_select_csv")}
                <input type="file" accept=".csv" bind:files onchange={handleFileUpload}/>
            </label>
            
            
            {#if files && files.length>0 && files[0]}
                <p class="file-info">{$t("uploadCoordFile.label_selected_file")} ({files[0]?.size} bytes): <strong>{files[0]?.name}</strong></p>
            {/if}

            {#if errorMessage}
                <p class="error">{errorMessage}</p>
            {/if}

            <!-- Render the parsed data into a table -->
            {#if parsedData}
                <div class="table-container">
                    <table>
                        <thead>
                        <tr class="p-1">
                            {#each Object.keys(parsedData[0]) as header (header)}
                            <th class="p-1 bg-[#f4f4f4] dark:bg-black">{header}</th>
                            {/each}
                        </tr>
                        </thead>
                        <tbody>
                        {#each parsedData as row (row)}
                            <tr class="p-2">
                            {#each Object.values(row) as value}
                                <td class="pr-12">{value}</td>
                            {/each}
                            </tr>
                        {/each}
                        </tbody>
                    </table>
                </div>

                <Button onclick={applyListOfCoords} variant="outline" 
                    class="text-red-500 w-full">
                    {#if processingMsg}
                    <Spinner class="text-red-500 size-4"/>
                    <!-- processing request... -->
                    {$t("uploadCoordFile.label_processing_request_coords")}
                    {:else}
                    {$t("uploadCoordFile.label_processCoords")}
                    {/if}
                </Button>
            {/if}
        </div>
        
    </div>

    
</div>

<style>
    label {
        /* display: flex; */
        flex-direction: column;
        /* gap: 0.5rem; */
        font-size: 0.8rem;
        /* color: #34495e; */
    }
    .upload-btn {
        display: inline-block;
        margin: 0.5rem 1.5rem;
        padding: 0.5rem 2rem;
        color: #5581e1;
        border-radius: 4px;
        border: 2px solid #5581e1;
        cursor: pointer;
        font-weight: bold;
    }
    .upload-btn input {
        display: none;
    }
    .file-info {
        margin-top: 0.5rem;
        color: #555;
    }
    .error {
        color: red;
        font-weight: bold;
    }
/*     
    input {
        padding: 0.5rem;
        border: 1px solid #ddd;
        border-radius: 4px;
        font-size: 1rem;
    }

    input:focus {
        outline: none;
        border-color: #3498db;
        box-shadow: 0 0 0 2px rgba(52, 152, 219, 0.2);
    }

    input.coords {
        width: 140px;
        border-radius: 4px;
        height:30px;
    }
    select.nurserysites {
        padding: 0.5rem;
        border-radius: 4px;
        height:35px;
        width: 100%;
    } */
</style>

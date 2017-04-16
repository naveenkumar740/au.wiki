`	<div>
		<!-- The first select list -->
		Region: <select id='region' name="slist1"
			onchange="SList.getSelect(this.value);">
			<option>- - -</option>
			<option value="UC">UC</option>
			<option value="EU">EU</option>
		</select>
	</div>
	<!-- Tags for the other 2 dropdown list, and for text-content -->
	<div>
		<span id="slist2"></span>
	</div>
	<div>
		<span id="slist3"></span>
	</div>
	<div>
		<span id="slist4"></span>
	</div>
	<div id="input_data"></div>
	<div id="scontent"></div>
	<div id="generate_div"></div>

	<script>
		var SList = new Object(); // JS object that stores data for options

		SList.useCase = {
			"UC" : [ 'Scan', 'Tune', 'Switch Input', 'Block Input' ],
			"EU" : [ 'Unavailable' ],
		};

		SList.scan = {
			"Scan" : [ 'Full scan (Cable & Analog)', 'Cable', 'Antenna' ]
		};

		SList.tune = {
			"Tune" : [ 'Analog', 'Digital' ]
		};

		SList.switch_input = {
			'Switch Input' : [ 'TV', 'HDMI1', 'HDMI2', 'HDMI3', 'HDMI4',
					'Component', 'Composite' ]
		};

		SList.block_input = {
			'Block Input' : [ 'TV', 'HDMI1', 'HDMI2', 'HDMI3', 'HDMI4',
					'Component', 'Composite' ]
		};

		SList.full_scan = {};

		SList.cable = {};

		SList.antenna = {};

		SList.analog = {};

		SList.digital = {};

		SList.is_block = {
			'TV' : [ 'Block', 'Unblock' ],
			'HDMI1' : [ 'Block', 'Unblock' ],
			'HDMI2' : [ 'Block', 'Unblock' ],
			'HDMI3' : [ 'Block', 'Unblock' ],
			'HDMI4' : [ 'Block', 'Unblock' ],
			'Component' : [ 'Block', 'Unblock' ],
			'Composite' : [ 'Block', 'Unblock' ]
		};

		SList.default_property = {};

		/*
		 Property with content associated to the options of the third select list
		 The key in this object must be the same with the values (options) added in each Array in "slist3" above
		 The values of each key represent the content displayed after the user selects an option in 3rd dropdown list
		 */
		SList.scontent = {
			"s2o1_1_opt1" : 'Content for s2o1_1_opt1',
			"s2o1_1_opt2" : 'Content for s2o1_1_opt2',
			"s2o1_2_opt1" : 'Content for s2o1_2_opt1',
			"s2o1_2_opt2" : 'Content for s2o1_2_opt2',
			"s2o2_1_opt1" : 'Content for s2o2_1_opt1',
			"s2o2_1_opt2" : 'Content for s2o2_1_opt2',
			"s2o2_2_opt1" : 'Content for s2o2_2_opt1',
			"s2o2_2_opt2" : 'Content for s2o2_2_opt2',
		};

		function getProperty(option) {
			var property = 'default_property';
			switch (option) {
			case 'UC':
			case 'EU':
				property = 'useCase';
				break;
			case 'Scan':
				property = 'scan';
				break;
			case 'Tune':
				property = 'tune';
				break;
			case 'Switch Input':
				property = 'switch_input';
				break;
			case 'Block Input':
				property = 'block_input';
				break;
			case 'Full scan (Cable & Analog)':
				property = 'full_scan';
				break;
			case 'Cable':
				property = 'cable';
				break;
			case 'Antenna':
				property = 'antenna';
				break;
			case 'Analog':
				property = 'analog';
				break;
			case 'Digital':
				property = 'digital';
				break;
			case 'TV':
			case 'HDMI1':
			case 'HDMI2':
			case 'HDMI3':
			case 'HDMI4':
			case 'Component':
			case 'Composite':
				if (document.getElementsByName('slist2')[0].value == 'Block Input') {
					property = 'is_block';
				}
				// console.log("getProperty() :: property :: " + property);
				break;
			case 'Block':
			case 'Unblock':
				break
			default:
				console.log("getProperty() :: default case");
				property = '';
				break;
			}
			return property;
		}

		var txtsl2 = 'Select Option:'; // text for the seccond dropdown list
		var txtsl3 = 'Select Option:'; // text for the third dropdown list

		// function to get the dropdown list, or content
		SList.getSelect = function(option) {
			document.getElementById('scontent').innerHTML = ''; // empty option-content
			console.log("option :: " + option);
			var property = getProperty(option);
			console.log("Property :: " + property);
			if (SList[property][option]) {
				console.log(SList[property][option]);
				// console.log('Inside if');
				if (property == 'scontent') {
					// console.log('Inside Nested if');
					document.getElementById('scontent').innerHTML = SList[slist][option];
				} else {
					console.log('Inside Nested Else');
					var addata = '<option>- - -</option>';
					for (var i = 0; i < SList[property][option].length; i++) {
						addata += '<option value="'+SList[property][option][i]+'">'
								+ SList[property][option][i] + '</option>';
					}

					// cases for each dropdown list
					switch (property) {
					case 'useCase':
						document.getElementById('slist2').innerHTML = txtsl2
								+ ' <select name="slist2" onchange="SList.getSelect(this.value);">'
								+ addata + '</select>';
						document.getElementById('slist3').innerHTML = '';
						break;
					case 'scan':
					case 'tune':
					case 'switch_input':
					case 'block_input':
						document.getElementById('slist3').innerHTML = txtsl2
								+ ' <select name="slist3" onchange="SList.getSelect(this.value);">'
								+ addata + '</select>';
						// document.getElementById('slist4').innerHTML = '';
						reset('slist4');
						reset('input_data');
						reset('scontent');
						reset('generate_div');
						break;
					case 'is_block':
						document.getElementById('slist4').innerHTML = txtsl2
								+ ' <select name="slist4" onchange="SList.getSelect(this.value);">'
								+ addata + '</select>';
						//								drawGenerateButton();
						break;
					}
				}
			} else if (option == 'Digital') {
				// console.log('Inside Digital');
				document.getElementById('input_data').innerHTML = 'Enter Major Number:<br>'
						+ ' <input id="major_number" onkeyup="validate(this.value);"></input><br>'
						+ 'Enter Minor Number<br> <input id="minor_number" onkeyup="validate(this.value);">'
						+ '</input><br><input id="submit_button" type="button" name="submit" value="A" onclick="print();" disabled></input>';
				// document.getElementById('slist3').innerHTML = '';
			} else if (option == 'Analog') {
				// console.log('Inside Analog');
				document.getElementById('input_data').innerHTML = 'Enter Channel Number:<br>'
						+ ' <input id="major_number" onkeyup="validate(this.value);"></input><br>'
						+ ' <input id="submit_button" type="button" name="submit" value="A" onclick="print();" disabled></input>';
				// document.getElementById('slist3').innerHTML = '';
			} else {
				// console.log('Inside Else');
				// empty the tags for select lists
				if (property == 'slist2') {
					document.getElementById('slist2').innerHTML = '';
					document.getElementById('slist3').innerHTML = '';
				} else if (property == 'slist3') {
					document.getElementById('slist3').innerHTML = '';
				} else if (property == 'full_scan' || property == 'cable'
						|| property == 'antenna'
						|| property == 'default_property') {
					// console.log('full_scan');
					// document.getElementById('generate_div').innerHTML = '<br><input id="gen_button" type="button" value="Generate" name="Generate" onclick="gen();"></input>';
					drawGenerateButton();
				} else {
					console.log('Invalid condition');
				}
			}
		}

		function drawGenerateButton() {
			document.getElementById('generate_div').innerHTML = '<br><input id="gen_button" type="button" value="Generate" name="Generate" onclick="gen();"></input>';
		}

		function reset(id) {
			document.getElementById(id).innerHTML = '';
		}

		function gen() {
			alert("Gen!!!");
		}

		function validate(value) {
			if (value.length > 0) {
				document.getElementById('submit_button').disabled = false;
			} else {
				document.getElementById('submit_button').disabled = true;
			}
		}

		function print() {
			var minor_number = document.getElementById('minor_number').value;
			if (minor_number == '' || minor_number < 0) {
				minor_number = 0;
			}
			document.getElementById('scontent').innerHTML = 'Hello '
					+ document.getElementById('major_number').value + '.'
					+ minor_number;
		}
`Welcome to the au wiki!

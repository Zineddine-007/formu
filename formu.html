import React, { useState } from 'react';

// Main App component that holds the state and renders the current page
export default function App() {
  // State to keep track of the current page
  const [currentPage, setCurrentPage] = useState(1);
  
  // State to store all the form data, now initialized with all fields
  const [formData, setFormData] = useState({
    firstName: '',
    lastName: '',
    email: '',
    phone: '',
    agreement: false,
    address: '',
    buildingType: '',
    garageType: '',
    appliances: {
      airConditioner: false,
      electricCooktop: false,
      electricDryer: false,
      electricWaterHeater: false,
      poolHotTub: false,
      solar: false,
    },
    accessibleSpaces: {
      attic: false,
      basement: false,
      crawlspace: false,
    },
    panelFloorLocation: '',
    panelRoomLocation: '',
    panelSpaceFinished: '',
    chargerType: '',
    chargerManufacturer: '',
    chargerModel: '',
    hasSecondVehicle: false,
    vehicleMake: '',
    vehicleModel: '',
    vehicleYear: '', 
    distanceToPanel: '',
    agreeToTerms: false,
    installDate: '',
    installTime: ''
  });

  // Function to go to the next page
  const nextPage = () => {
    setCurrentPage(prev => prev + 1);
  };

  // Function to go to the previous page
  const prevPage = () => {
    setCurrentPage(prev => prev - 1);
  };

  // Function to update form data, including nested objects
  const handleInputChange = (e) => {
    const { name, value, type, checked } = e.target;
    // Handle nested state for checkboxes
    if (name.includes('.')) {
      const [parent, child] = name.split('.');
      setFormData(prev => ({
        ...prev,
        [parent]: {
          ...prev[parent],
          [child]: checked,
        }
      }));
    } else {
      setFormData(prev => ({
        ...prev,
        [name]: type === 'checkbox' ? checked : value
      }));
    }
  };
  
  // Render the appropriate page based on the currentPage state
  const renderPage = () => {
    switch (currentPage) {
      case 1:
        return <Page1 formData={formData} handleInputChange={handleInputChange} nextPage={nextPage} />;
      case 2:
        return <Page2 formData={formData} handleInputChange={handleInputChange} nextPage={nextPage} prevPage={prevPage} />;
      case 3:
        return <Page3 formData={formData} handleInputChange={handleInputChange} nextPage={nextPage} prevPage={prevPage} />;
      case 4:
        return <Page4 formData={formData} handleInputChange={handleInputChange} nextPage={nextPage} prevPage={prevPage} />;
      case 5:
        return <Page5 formData={formData} handleInputChange={handleInputChange} prevPage={prevPage} />;
      default:
        return <Page1 formData={formData} handleInputChange={handleInputChange} nextPage={nextPage} />;
    }
  };

  return (
    <div className="bg-gray-50 flex items-center justify-center min-h-screen font-sans">
      <div className="bg-white rounded-2xl shadow-2xl p-8 w-full max-w-2xl">
        {/* Header with Logo and Progress Bar */}
        <Header currentPage={currentPage} />
        
        {/* Render the current page */}
        {renderPage()}
      </div>
    </div>
  );
}

// Header component with the logo and progress bar
const Header = ({ currentPage }) => (
  <header className="mb-8">
    <h1 className="text-3xl font-extrabold text-center mb-6 text-gray-800">CallValueAI</h1>
    <div className="flex items-center justify-between relative w-full max-w-md mx-auto">
      {/* The gray line behind the steps */}
      <div className="absolute top-1/2 left-0 w-full h-0.5 bg-gray-200 transform -translate-y-1/2"></div>
      
      {/* The steps - now 5 pages */}
      {[1, 2, 3, 4, 5].map(step => (
        <div key={step} className="relative z-10 transition-all duration-300">
          <div className={`w-10 h-10 rounded-full flex items-center justify-center font-bold text-lg border-2 ${currentPage >= step ? 'bg-green-500 border-green-500 text-white shadow-md' : 'bg-gray-200 border-gray-200 text-gray-500'}`}>
            {step}
          </div>
        </div>
      ))}
    </div>
  </header>
);

// Component for the first page of the form
const Page1 = ({ formData, handleInputChange, nextPage }) => {
  // The options for the garage type will change based on the building type
  const singleFamilyGarageOptions = ["Attached garage", "Detached garage", "No garage"];
  const multiFamilyGarageOptions = ["Private garage", "Shared garage"];
  
  // Conditionally set garage options
  const garageOptions = formData.buildingType === "Single-family home" 
    ? singleFamilyGarageOptions 
    : multiFamilyGarageOptions;
  const showGarageType = formData.buildingType !== "Commercial";

  // Check if all fields are filled to enable the "Next" button, with conditional logic for the garage type
  const isFormValid = formData.firstName && formData.lastName && formData.email && formData.phone && formData.agreement && formData.address && formData.buildingType && (showGarageType ? formData.garageType : true);
  
  return (
    <main>
      <h2 className="text-2xl font-semibold mb-2 text-gray-800">Your contact info and address</h2>
      <p className="text-gray-600 mb-6">Please provide your contact information and the installation address so we can confirm if it is within our coverage area.</p>

      <form onSubmit={(e) => { e.preventDefault(); nextPage(); }}>
        <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
          {/* First Name */}
          <div className="form-group">
            <label htmlFor="firstName" className="font-semibold text-sm mb-1 block text-gray-700">First name</label>
            <input type="text" id="firstName" name="firstName" value={formData.firstName} onChange={handleInputChange} placeholder="Jessie" className="w-full p-3 border border-gray-300 rounded-md focus:ring-green-500 focus:border-green-500 transition duration-200" />
          </div>

          {/* Last Name */}
          <div className="form-group">
            <label htmlFor="lastName" className="font-semibold text-sm mb-1 block text-gray-700">Last name</label>
            <input type="text" id="lastName" name="lastName" value={formData.lastName} onChange={handleInputChange} placeholder="Smith" className="w-full p-3 border border-gray-300 rounded-md focus:ring-green-500 focus:border-green-500 transition duration-200" />
          </div>
        </div>

        {/* Email Address */}
        <div className="form-group mt-6">
          <label htmlFor="email" className="font-semibold text-sm mb-1 block text-gray-700">Email address</label>
          <input type="email" id="email" name="email" value={formData.email} onChange={handleInputChange} placeholder="jessie.smith@example.com" className="w-full p-3 border border-gray-300 rounded-md focus:ring-green-500 focus:border-green-500 transition duration-200" />
        </div>

        {/* Phone Number */}
        <div className="form-group mt-6">
          <label htmlFor="phone" className="font-semibold text-sm mb-1 block text-gray-700">Phone number</label>
          <input type="tel" id="phone" name="phone" value={formData.phone} onChange={handleInputChange} placeholder="(555) 123-4567" className="w-full p-3 border border-gray-300 rounded-md focus:ring-green-500 focus:border-green-500 transition duration-200" />
        </div>

        {/* Agreement Checkbox */}
        <div className="form-group mt-6 bg-gray-100 p-4 rounded-lg flex items-start border border-gray-200">
          <input type="checkbox" id="agreement" name="agreement" checked={formData.agreement} onChange={handleInputChange} className="mt-1 h-5 w-5 text-green-500 border-gray-300 rounded focus:ring-green-500 transition duration-200" />
          <label htmlFor="agreement" className="ml-3 text-sm text-gray-600">I agree that CallValueAI may call or text me at the phone number I've provided about installation services. Calls and texts may be automated. Consent is not required to make a purchase. Message and data rates may apply.</label>
        </div>

        {/* Installation Address */}
        <div className="form-group mt-6">
          <label htmlFor="address" className="font-semibold text-sm mb-1 block text-gray-700">Installation address</label>
          <input type="text" id="address" name="address" value={formData.address} onChange={handleInputChange} placeholder="123 Main St, Anytown, USA" className="w-full p-3 border border-gray-300 rounded-md focus:ring-green-500 focus:border-green-500 transition duration-200" />
        </div>
        
        {/* Building Type Dropdown */}
        <div className="form-group mt-6">
          <label htmlFor="buildingType" className="font-semibold text-sm mb-1 block text-gray-700">Building type</label>
          <select id="buildingType" name="buildingType" value={formData.buildingType} onChange={handleInputChange} className="w-full p-3 border border-gray-300 rounded-md bg-white focus:ring-green-500 focus:border-green-500 transition duration-200">
            <option value="" disabled>Select an option</option>
            <option>Single-family home</option>
            <option>Multi-family home or condo</option>
          </select>
        </div>

        {/* Garage Type Dropdown (Conditional) */}
        {showGarageType && (
          <div className="form-group mt-6">
            <label htmlFor="garageType" className="font-semibold text-sm mb-1 block text-gray-700">
              {formData.buildingType === "Single-family home" ? "Single-family garage type" : "Multi-family garage type"}
            </label>
            <select id="garageType" name="garageType" value={formData.garageType} onChange={handleInputChange} className="w-full p-3 border border-gray-300 rounded-md bg-white focus:ring-green-500 focus:border-green-500 transition duration-200" disabled={!formData.buildingType}>
              <option value="" disabled>Select an option</option>
              {garageOptions.map(option => (
                <option key={option}>{option}</option>
              ))}
            </select>
          </div>
        )}

        {/* Next Button */}
        <div className="mt-8">
          <button type="submit" disabled={!isFormValid} className={`w-full text-white font-bold py-3 px-4 rounded-md transition duration-300 transform hover:-translate-y-0.5 ${isFormValid ? 'bg-green-500 hover:bg-green-600 shadow-lg' : 'bg-green-300 cursor-not-allowed'}`}>Next</button>
        </div>
      </form>
    </main>
  );
};

// Component for the new second page of the form
const Page2 = ({ formData, handleInputChange, nextPage, prevPage }) => {
  const appliancesList = [
    { name: 'airConditioner', label: 'Air conditioner or electric heating' },
    { name: 'electricCooktop', label: 'Electric cooktop, range, or oven' },
    { name: 'electricDryer', label: 'Electric dryer' },
    { name: 'electricWaterHeater', label: 'Electric water heater' },
    { name: 'poolHotTub', label: 'Pool, hot tub, or spa' },
    { name: 'solar', label: 'Solar' },
  ];

  const accessibleSpacesList = [
    { name: 'attic', label: 'Attic' },
    { name: 'basement', label: 'Basement' },
    { name: 'crawlspace', label: 'Crawlspace' },
  ];

  // Check if at least one appliance and one accessible space are checked
  const isFormValid = Object.values(formData.appliances).some(Boolean) && Object.values(formData.accessibleSpaces).some(Boolean);

  return (
    <main>
      <h2 className="text-2xl font-semibold mb-2 text-gray-800">What appliances are installed in your home?</h2>
      <p className="text-gray-600 mb-6">This helps us calculate the electrical load of your home, so we can safely install your equipment.</p>

      <form onSubmit={(e) => { e.preventDefault(); nextPage(); }}>
        <div className="space-y-4">
          {appliancesList.map(appliance => (
            <div 
              key={appliance.name} 
              className={`form-group p-4 rounded-lg flex items-start border-2 transition-all duration-200 cursor-pointer ${formData.appliances[appliance.name] ? 'bg-green-50 border-green-500 shadow-sm' : 'bg-gray-100 border-gray-200 hover:bg-gray-200'}`}
              onClick={() => handleInputChange({ target: { name: `appliances.${appliance.name}`, checked: !formData.appliances[appliance.name], type: 'checkbox' } })}
            >
              <input 
                type="checkbox" 
                id={appliance.name} 
                name={`appliances.${appliance.name}`} 
                checked={formData.appliances[appliance.name]} 
                onChange={handleInputChange} 
                className="mt-1 h-5 w-5 text-green-500 border-gray-300 rounded focus:ring-green-500" 
              />
              <label htmlFor={appliance.name} className="ml-3 text-sm text-gray-800 font-semibold cursor-pointer">{appliance.label}</label>
            </div>
          ))}
        </div>

        <h3 className="text-xl font-semibold mt-8 mb-2 text-gray-800">Is there an accessible attic, basement, or crawlspace?</h3>
        <p className="text-gray-600 mb-6">If yes, check all that apply.</p>
        <div className="space-y-4">
          {accessibleSpacesList.map(space => (
            <div 
              key={space.name} 
              className={`form-group p-4 rounded-lg flex items-start border-2 transition-all duration-200 cursor-pointer ${formData.accessibleSpaces[space.name] ? 'bg-green-50 border-green-500 shadow-sm' : 'bg-gray-100 border-gray-200 hover:bg-gray-200'}`}
              onClick={() => handleInputChange({ target: { name: `accessibleSpaces.${space.name}`, checked: !formData.accessibleSpaces[space.name], type: 'checkbox' } })}
            >
              <input 
                type="checkbox" 
                id={space.name} 
                name={`accessibleSpaces.${space.name}`} 
                checked={formData.accessibleSpaces[space.name]} 
                onChange={handleInputChange} 
                className="mt-1 h-5 w-5 text-green-500 border-gray-300 rounded focus:ring-green-500" 
              />
              <label htmlFor={space.name} className="ml-3 text-sm text-gray-800 font-semibold cursor-pointer">{space.label}</label>
            </div>
          ))}
        </div>
        <p className="text-gray-500 mt-4 text-xs">The attic, basement, or crawlspace is "accessible" if it is possible for a person to enter and move around to perform the installation.</p>
        
        <div className="mt-8 flex justify-between">
          <button type="button" onClick={prevPage} className="w-1/2 mr-2 bg-gray-200 text-gray-700 font-bold py-3 px-4 rounded-md hover:bg-gray-300 transition duration-300 transform hover:-translate-y-0.5">Previous</button>
          <button type="submit" disabled={!isFormValid} className={`w-1/2 ml-2 text-white font-bold py-3 px-4 rounded-md transition duration-300 transform hover:-translate-y-0.5 ${isFormValid ? 'bg-green-500 hover:bg-green-600 shadow-lg' : 'bg-green-300 cursor-not-allowed'}`}>Next</button>
        </div>
      </form>
    </main>
  );
};

// Component for the new third page (formerly Page 3)
const Page3 = ({ formData, handleInputChange, nextPage, prevPage }) => {
  // Determine if the form is valid based on conditional logic
  const isFormValid = formData.panelFloorLocation && (
    formData.panelFloorLocation === "I don't know" ||
    (formData.panelFloorLocation === "Ground level" && formData.panelRoomLocation) ||
    (formData.panelFloorLocation === "Basement or crawlspace" && formData.panelSpaceFinished)
  );

  const panelFloorLocations = ["Basement or crawlspace", "Ground level", "I don't know", "Other"];
  const panelRoomLocations = ["Garage", "Laundry or utility room", "Outdoors", "Other"];
  const panelSpaceFinishedStates = ["Fully finished", "Partially finished", "Unfinished"];

  return (
    <main>
      <h2 className="text-2xl font-semibold mb-2 text-gray-800">Where is your main electrical panel located?</h2>
      <p className="text-gray-600 mb-6">This helps us determine the best path to run wire when installing your equipment.</p>
      
      {/* Dynamic alert box */}
      {formData.panelFloorLocation === "I don't know" && (
        <div className="bg-green-100 border border-green-400 text-green-700 px-4 py-3 rounded-lg relative mb-6" role="alert">
          <div className="flex items-center">
            <svg className="h-5 w-5 mr-3 text-green-500" fill="currentColor" viewBox="0 0 20 20" xmlns="http://www.w3.org/2000/svg">
              <path d="M10 .5C4.72.5 .5 4.72 .5 10s4.22 9.5 9.5 9.5S19.5 15.28 19.5 10 15.28 .5 10 .5zm-1 5A1 1 0 0110 5a1 1 0 010 2 1 1 0 010-2zm1 4a1 1 0 010 2v4a1 1 0 010 2z"/>
            </svg>
            <p className="font-bold">Got it!</p>
          </div>
          <p className="text-sm">You won't be asked for location info again in this process. However, we might need to schedule a video call later to figure out the spot for your panel and charger installation.</p>
          <button type="button" onClick={() => handleInputChange({ target: { name: 'panelFloorLocation', value: '' } })} className="text-sm text-green-500 underline mt-2">Undo</button>
        </div>
      )}

      <form onSubmit={(e) => { e.preventDefault(); nextPage(); }}>
        <div className="form-group mb-6">
          <label htmlFor="panelFloorLocation" className="font-semibold text-sm mb-1 block text-gray-700">On what floor is the panel located?</label>
          <select 
            id="panelFloorLocation" 
            name="panelFloorLocation" 
            value={formData.panelFloorLocation} 
            onChange={handleInputChange} 
            className="w-full p-3 border border-gray-300 rounded-md bg-white focus:ring-green-500 focus:border-green-500 transition duration-200"
          >
            <option value="" disabled>Select a location</option>
            {panelFloorLocations.map(location => (
              <option key={location}>{location}</option>
            ))}
          </select>
        </div>
        
        {/* Conditional dropdown for Ground Level */}
        {formData.panelFloorLocation === "Ground level" && (
          <div className="form-group mb-6">
            <label htmlFor="panelRoomLocation" className="font-semibold text-sm mb-1 block text-gray-700">In what room is the panel located?</label>
            <select 
              id="panelRoomLocation" 
              name="panelRoomLocation" 
              value={formData.panelRoomLocation} 
              onChange={handleInputChange} 
              className="w-full p-3 border border-gray-300 rounded-md bg-white focus:ring-green-500 focus:border-green-500 transition duration-200"
            >
              <option value="" disabled>Select a room</option>
              {panelRoomLocations.map(room => (
                <option key={room}>{room}</option>
              ))}
            </select>
          </div>
        )}

        {/* Conditional dropdown for Basement/Crawlspace */}
        {formData.panelFloorLocation === "Basement or crawlspace" && (
          <div className="form-group mb-6">
            <label htmlFor="panelSpaceFinished" className="font-semibold text-sm mb-1 block text-gray-700">How finished is the space?</label>
            <select 
              id="panelSpaceFinished" 
              name="panelSpaceFinished" 
              value={formData.panelSpaceFinished} 
              onChange={handleInputChange} 
              className="w-full p-3 border border-gray-300 rounded-md bg-white focus:ring-green-500 focus:border-green-500 transition duration-200"
            >
              <option value="" disabled>Select a finished state</option>
              {panelSpaceFinishedStates.map(state => (
                <option key={state}>{state}</option>
              ))}
            </select>
          </div>
        )}

        <div className="mt-8 flex justify-between">
          <button type="button" onClick={prevPage} className="w-1/2 mr-2 bg-gray-200 text-gray-700 font-bold py-3 px-4 rounded-md hover:bg-gray-300 transition duration-300 transform hover:-translate-y-0.5">Previous</button>
          <button type="submit" disabled={!isFormValid} className={`w-1/2 ml-2 text-white font-bold py-3 px-4 rounded-md transition duration-300 transform hover:-translate-y-0.5 ${isFormValid ? 'bg-green-500 hover:bg-green-600 shadow-lg' : 'bg-green-300 cursor-not-allowed'}`}>Next</button>
        </div>
      </form>
    </main>
  );
};

// Component for the fourth page with the new equipment and vehicle fields
const Page4 = ({ formData, handleInputChange, nextPage, prevPage }) => {
  // Fix the bug: The form is valid if a charger choice is made, and vehicle info is provided.
  // The isChargerSectionValid checks if 'No' is selected, requiring make and model, OR if 'Yes' is selected (which doesn't require extra fields here).
  const isChargerSectionValid = (formData.chargerType === 'No' && formData.chargerManufacturer && formData.chargerModel) || (formData.chargerType === 'Yes');
  
  // The form is now valid if the charger section is valid AND all vehicle fields are filled.
  const isFormValid = isChargerSectionValid && formData.vehicleMake && formData.vehicleModel && formData.vehicleYear;

  const handleChargerTypeChange = (value) => {
    handleInputChange({ target: { name: 'chargerType', value: value } });
    if (value === 'Yes') {
      handleInputChange({ target: { name: 'chargerManufacturer', value: '' } });
      handleInputChange({ target: { name: 'chargerModel', value: '' } });
    }
  };

  return (
    <main>
      <h2 className="text-2xl font-semibold mb-2 text-gray-800">Select your equipment</h2>
      <p className="text-gray-600 mb-6">We'll help you determine the best product for your needs. Answer the questions below to get a personalized recommendation.</p>

      <form onSubmit={(e) => { e.preventDefault(); nextPage(); }}>
        {/* Do you need to purchase an EV charger? */}
        <div className="form-group mb-6">
          <label className="font-semibold text-sm mb-1 block text-gray-700">Do you need to purchase an EV charger?</label>
          <div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <button
              type="button"
              className={`p-4 rounded-md border-2 transition-all duration-200 ${formData.chargerType === 'Yes' ? 'bg-green-50 border-green-500 shadow-sm' : 'bg-gray-100 border-gray-200 hover:bg-gray-200'}`}
              onClick={() => handleChargerTypeChange('Yes')}
            >
              Yes
            </button>
            <button
              type="button"
              className={`p-4 rounded-md border-2 transition-all duration-200 ${formData.chargerType === 'No' ? 'bg-green-50 border-green-500 shadow-sm' : 'bg-gray-100 border-gray-200 hover:bg-gray-200'}`}
              onClick={() => handleChargerTypeChange('No')}
            >
              No
              <p className="text-sm text-gray-500">I have the charger I'd like to install</p>
            </button>
          </div>
        </div>

        {/* Conditional fields based on charger purchase choice */}
        {formData.chargerType === 'No' && (
          <>
            {/* Charger Manufacturer */}
            <div className="form-group mt-6">
              <label htmlFor="chargerManufacturer" className="font-semibold text-sm mb-1 block text-gray-700">What type of EV charger do you have?</label>
              <input
                type="text"
                id="chargerManufacturer"
                name="chargerManufacturer"
                value={formData.chargerManufacturer}
                onChange={handleInputChange}
                placeholder="Make"
                className="w-full p-3 border border-gray-300 rounded-md focus:ring-green-500 focus:border-green-500 transition duration-200"
              />
            </div>
            {/* Charger Model */}
            <div className="form-group mt-6">
              <label htmlFor="chargerModel" className="font-semibold text-sm mb-1 block text-gray-700">Model</label>
              <input
                type="text"
                id="chargerModel"
                name="chargerModel"
                value={formData.chargerModel}
                onChange={handleInputChange}
                placeholder="Model"
                className="w-full p-3 border border-gray-300 rounded-md focus:ring-green-500 focus:border-green-500 transition duration-200"
              />
            </div>
          </>
        )}

        {/* Vehicle Information section */}
        <h3 className="text-xl font-semibold mt-8 mb-2 text-gray-800">What vehicle do you need to charge?</h3>
        {/* Make, Model and Year inputs */}
        <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
          <div className="form-group">
            <label htmlFor="vehicleMake" className="font-semibold text-sm mb-1 block text-gray-700">Make</label>
            <input
              type="text"
              id="vehicleMake"
              name="vehicleMake"
              value={formData.vehicleMake}
              onChange={handleInputChange}
              placeholder="Make"
              className="w-full p-3 border border-gray-300 rounded-md focus:ring-green-500 focus:border-green-500 transition duration-200"
            />
          </div>
          <div className="form-group">
            <label htmlFor="vehicleModel" className="font-semibold text-sm mb-1 block text-gray-700">Model</label>
            <input
              type="text"
              id="vehicleModel"
              name="vehicleModel"
              value={formData.vehicleModel}
              onChange={handleInputChange}
              placeholder="Model"
              className="w-full p-3 border border-gray-300 rounded-md focus:ring-green-500 focus:border-green-500 transition duration-200"
            />
          </div>
          {/* New Year input field */}
          <div className="form-group">
            <label htmlFor="vehicleYear" className="font-semibold text-sm mb-1 block text-gray-700">Year</label>
            <input
              type="text"
              id="vehicleYear"
              name="vehicleYear"
              value={formData.vehicleYear}
              onChange={handleInputChange}
              placeholder="Year"
              className="w-full p-3 border border-gray-300 rounded-md focus:ring-green-500 focus:border-green-500 transition duration-200"
            />
          </div>
        </div>

        <div className="form-group mt-6 bg-gray-100 p-4 rounded-lg flex items-start border border-gray-200">
          <input type="checkbox" id="hasSecondVehicle" name="hasSecondVehicle" checked={formData.hasSecondVehicle} onChange={handleInputChange} className="mt-1 h-5 w-5 text-green-500 border-gray-300 rounded focus:ring-green-500" />
          <label htmlFor="hasSecondVehicle" className="ml-3 text-sm text-gray-600">I have a second electric vehicle.</label>
        </div>

        <div className="mt-8 flex justify-between">
          <button type="button" onClick={prevPage} className="w-1/2 mr-2 bg-gray-200 text-gray-700 font-bold py-3 px-4 rounded-md hover:bg-gray-300 transition duration-300 transform hover:-translate-y-0.5">Previous</button>
          <button type="submit" disabled={!isFormValid} className={`w-1/2 ml-2 text-white font-bold py-3 px-4 rounded-md transition duration-300 transform hover:-translate-y-0.5 ${isFormValid ? 'bg-green-500 hover:bg-green-600 shadow-lg' : 'bg-green-300 cursor-not-allowed'}`}>Next</button>
        </div>
      </form>
    </main>
  );
};

// Component for the fifth page (formerly Page 4)
const Page5 = ({ formData, handleInputChange, prevPage }) => {
  const distanceOptions = [
    "Less than 5 ft or other side of wall",
    "5-15 ft",
    "15-30 ft",
    "30-50 ft",
    "50-75 ft",
    "75-100 ft",
    "100-150 ft",
    "I don't know"
  ];

  // The form is valid if a distance is selected and the user agrees to the terms
  const isFormValid = formData.distanceToPanel && formData.agreeToTerms;

  return (
    <main>
      <h2 className="text-2xl font-semibold mb-2 text-gray-800">Install location</h2>
      <p className="text-gray-600 mb-6">How far away is your preferred charger location from your electrical panel?</p>

      <form onSubmit={(e) => { e.preventDefault(); }}>
        {/* Distance to Panel */}
        <div className="form-group">
          <label htmlFor="distanceToPanel" className="font-semibold text-sm mb-1 block text-gray-700">Distance to panel</label>
          <select id="distanceToPanel" name="distanceToPanel" value={formData.distanceToPanel} onChange={handleInputChange} className="w-full p-3 border border-gray-300 rounded-md bg-white focus:ring-green-500 focus:border-green-500 transition duration-200">
            <option value="" disabled>Select an option</option>
            {distanceOptions.map(option => (
              <option key={option}>{option}</option>
            ))}
          </select>
        </div>
        
        {/* Explanatory text */}
        <p className="text-gray-500 mt-2 text-xs">We'll run a new circuit from your electrical panel to the charger mounting location. Learn more about estimating wire run length.</p>

        {/* Terms and Privacy Policy Checkbox */}
        <div className="form-group mt-6 bg-gray-100 p-4 rounded-lg flex items-start border border-gray-200">
          <input type="checkbox" id="agreeToTerms" name="agreeToTerms" checked={formData.agreeToTerms} onChange={handleInputChange} className="mt-1 h-5 w-5 text-green-500 border-gray-300 rounded focus:ring-green-500" />
          <label htmlFor="agreeToTerms" className="ml-3 text-sm text-gray-600">By checking this box, I agree to the <a href="#" className="text-green-500 underline">Terms</a> and <a href="#" className="text-green-500 underline">Privacy Policy</a> of CallValueAI.</label>
        </div>

        <div className="mt-8 flex justify-between">
          <button type="button" onClick={prevPage} className="w-1/2 mr-2 bg-gray-200 text-gray-700 font-bold py-3 px-4 rounded-md hover:bg-gray-300 transition duration-300 transform hover:-translate-y-0.5">Previous</button>
          <button type="submit" disabled={!isFormValid} className={`w-1/2 ml-2 text-white font-bold py-3 px-4 rounded-md transition duration-300 transform hover:-translate-y-0.5 ${isFormValid ? 'bg-green-500 hover:bg-green-600 shadow-lg' : 'bg-green-300 cursor-not-allowed'}`}>See price</button>
        </div>
      </form>
    </main>
  );
};

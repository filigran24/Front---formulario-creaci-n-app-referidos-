<img width="1356" height="622" alt="image" src="https://github.com/user-attachments/assets/5cfe45e7-ecf9-4d50-82d8-3318e27c512a" />

<img width="1346" height="622" alt="Captura de pantalla 2025-08-03 221138" src="https://github.com/user-attachments/assets/9e97ed31-4d6f-4467-8078-e7c4cd5ca73e" />

Codigo html:
import React, {
  useCallback,
  useEffect,
  useMemo,
  useRef,
  useState,
} from "react";
import Swal from "sweetalert2"; // Importa SweetAlert2
import flechas from "../../assets/images/flechas.png";
// Elimina esta línea si ya no necesitas los estilos básicos de Bootstrap
// import 'bootstrap/dist/css/bootstrap.min.css';
import lofoform from "../../assets/images/logoform.png";
import "./Referidos.css";
import { countries, cityes } from "./dataciudades";
import * as pdfjsLib from "pdfjs-dist";
import { useNavigate } from "react-router-dom";

pdfjsLib.GlobalWorkerOptions.workerSrc = `//cdnjs.cloudflare.com/ajax/libs/pdf.js/${pdfjsLib.version}/pdf.worker.min.js`;
pdfjsLib.GlobalWorkerOptions.workerSrc = `${process.env.PUBLIC_URL}/pdf.worker.min.js`;

function FormReferidos() {
  const navigate = useNavigate();
  // Estados para la carga de pdf
  const [cvFile, setCvFile] = useState(null);
  const [filePreviewUrl, setFilePreviewUrl] = useState(null); // URL para la vista previa
  const [isDragging, setIsDragging] = useState(false); // Estado para el efecto visual de arrastre
  const fileInputRef = useRef(null); // Referencia al input de tipo 'file' oculto

  // Estados para cada campo del formulario
  const [firstName, setFirstName] = useState("");
  const [lastName, setLastName] = useState("");
  const [email, setEmail] = useState("");
  const [countryCode, setCountryCode] = useState(""); // Estado para el código de país
  const [phone, setPhone] = useState("");

  // const [countryAll, setCountryAll]=useState([]);

  const [referralId, setReferralId] = useState("");
  const [previousWorkExperience, setPreviousWorkExperience] = useState(""); // 'yes', 'no', o ''
  const [selectedCountry, setSelectedCountry] = useState(null);
  const [selectedCity, setSelectedCity] = useState("");
  const [coments, setComents] = useState("");
  const [selectedAreaRol, setSelectedAreaRol] = useState("");
  const [searchTermArea, setSearchTermArea] = useState(""); // Lo que se muestra en el input de Área
  const [showDropdownArea, setShowDropdownArea] = useState(false); // Controla la visibilidad
  const dropdownRefArea = useRef(null); // Ref para el contenedor del dropdown
  const [showDropdown, setShowDropdown] = useState(false); // Estado para controlar la visibilidad del menú
  const dropdownRef = useRef(null); // Ref para detectar clics fuera del dropdown
  const [searchTermCountry, setSearchTermCountry] = useState("");
  const [showDropdownCountry, setShowDropdownCountry] = useState(false);
  const dropdownRefCountry = useRef(null);
  const inputRefCountry = useRef(null); //
  // ** Ya no necesitas estos estados para la alerta de Bootstrap **
  // const [showAlert, setShowAlert] = useState(false);
  // const [alertMessage, setAlertMessage] = useState('');
  // const [alertType, setAlertType] = useState('danger');
  // Nuevos estados para el campo de Ciudad
  const [searchTermCity, setSearchTermCity] = useState("");
  const [showDropdownCity, setShowDropdownCity] = useState(false);
  const dropdownRefCity = useRef(null);

  // Estados para la lógica de búsqueda de ciudades
  const [availableCities, setAvailableCities] = useState([]);
  const [searchTerm, setSearchTerm] = useState("");
  const [, setFilteredCities] = useState([]);

  // Array de códigos de país
  const countryCodes = useMemo(
    () => [
      { code: "+355", name: "Albania" },
      { code: "+213", name: "Algeria" },
      { code: "+54", name: "Argentina" },
      { code: "+61", name: "Australia" },
      { code: "+994", name: "Azerbaijan" },
      { code: "+973", name: "Bahrain" },
      { code: "+880", name: "Bangladesh" },
      { code: "+32", name: "Belgium" },
      { code: "+975", name: "Bhutan" },
      { code: "+591", name: "Bolivia" },
      { code: "+55", name: "Brazil" },
      { code: "+673", name: "Brunei" },
      { code: "+359", name: "Bulgaria" },
      { code: "+855", name: "Cambodia" },
      { code: "+56", name: "Chile" },
      { code: "+86", name: "China" },
      { code: "+57", name: "Colombia" },
      { code: "+682", name: "Cook Islands" },
      { code: "+506", name: "Costa Rica" },
      { code: "+385", name: "Croatia" },
      { code: "+420", name: "Czech Republic" },
      { code: "+45", name: "Denmark" },
      { code: "+243", name: "DR Congo" },
      { code: "+593", name: "Ecuador" },
      { code: "+20", name: "Egypt" },
      { code: "+503", name: "El Salvador" },
      { code: "+372", name: "Estonia" },
      { code: "+251", name: "Ethiopia" },
      { code: "+679", name: "Fiji" },
      { code: "+358", name: "Finland" },
      { code: "+33", name: "France" },
      { code: "+594", name: "French Guiana" },
      { code: "+689", name: "French Polynesia" },
      { code: "+995", name: "Georgia" },
      { code: "+49", name: "Germany" },
      { code: "+233", name: "Ghana" },
      { code: "+350", name: "Gibraltar" },
      { code: "+30", name: "Greece" },
      { code: "+590", name: "Guadeloupe" },
      { code: "+502", name: "Guatemala" },
      { code: "+504", name: "Honduras" },
      { code: "+852", name: "Hong Kong" },
      { code: "+354", name: "Iceland" },
      { code: "+91", name: "India" },
      { code: "+62", name: "Indonesia" },
      { code: "+964", name: "Iraq" },
      { code: "+353", name: "Ireland" },
      { code: "+972", name: "Israel" },
      { code: "+39", name: "Italy" },
      { code: "+81", name: "Japan" },
      { code: "+962", name: "Jordan" },
      { code: "+254", name: "Kenya" },
      { code: "+686", name: "Kiribati" },
      { code: "+965", name: "Kuwait" },
      { code: "+996", name: "Kyrgyzstan" },
      { code: "+856", name: "Laos" },
      { code: "+371", name: "Latvia" },
      { code: "+961", name: "Lebanon" },
      { code: "+370", name: "Lithuania" },
      { code: "+853", name: "Macau" },
      { code: "+60", name: "Malaysia" },
      { code: "+960", name: "Maldives" },
      { code: "+596", name: "Martinique" },
      { code: "+692", name: "Marshall Islands" },
      { code: "+52", name: "Mexico" },
      { code: "+691", name: "Micronesia" },
      { code: "+976", name: "Mongolia" },
      { code: "+212", name: "Morocco" },
      { code: "+95", name: "Myanmar" },
      { code: "+674", name: "Nauru" },
      { code: "+977", name: "Nepal" },
      { code: "+31", name: "Netherlands" },
      { code: "+687", name: "New Caledonia" },
      { code: "+64", name: "New Zealand" },
      { code: "+505", name: "Nicaragua" },
      { code: "+234", name: "Nigeria" },
      { code: "+683", name: "Niue" },
      { code: "+47", name: "Norway" },
      { code: "+968", name: "Oman" },
      { code: "+92", name: "Pakistan" },
      { code: "+680", name: "Palau" },
      { code: "+970", name: "Palestine" },
      { code: "+507", name: "Panama" },
      { code: "+675", name: "Papua New Guinea" },
      { code: "+595", name: "Paraguay" },
      { code: "+51", name: "Peru" },
      { code: "+63", name: "Philippines" },
      { code: "+48", name: "Poland" },
      { code: "+351", name: "Portugal" },
      { code: "+974", name: "Qatar" },
      { code: "+40", name: "Romania" },
      { code: "+7", name: "Russia" },
      { code: "+250", name: "Rwanda" },
      { code: "+685", name: "Samoa" },
      { code: "+966", name: "Saudi Arabia" },
      { code: "+65", name: "Singapore" },
      { code: "+677", name: "Solomon Islands" },
      { code: "+27", name: "South Africa" },
      { code: "+82", name: "South Korea" },
      { code: "+34", name: "Spain" },
      { code: "+94", name: "Sri Lanka" },
      { code: "+597", name: "Suriname" },
      { code: "+46", name: "Sweden" },
      { code: "+41", name: "Switzerland" },
      { code: "+963", name: "Syria" },
      { code: "+66", name: "Thailand" },
      { code: "+690", name: "Tokelau" },
      { code: "+676", name: "Tonga" },
      { code: "+216", name: "Tunisia" },
      { code: "+90", name: "Turkey" },
      { code: "+688", name: "Tuvalu" },
      { code: "+971", name: "UAE" },
      { code: "+380", name: "Ukraine" },
      { code: "+44", name: "UK" },
      { code: "+598", name: "Uruguay" },
      { code: "+1", name: "USA/Canada" },
      { code: "+998", name: "Uzbekistan" },
      { code: "+678", name: "Vanuatu" },
      { code: "+58", name: "Venezuela" },
      { code: "+84", name: "Vietnam" },
      { code: "+681", name: "Wallis and Futuna" },
      { code: "+263", name: "Zimbabwe" },
    ],
    []
  );

  const options = useMemo(
    () => [
      { rol: "Human Resources" },
      { rol: "IT" },
      { rol: "Marketing" },
      { rol: "Sales" },
      { rol: "Customer Service" },
      { rol: "Collections" },
      { rol: "Legal" },
      { rol: "Logistics" },
      { rol: "Finance" },
    ],
    []
  );

  // filtro de area to apply
  const filteredAreaApply = options.filter((apply) => {
    const lowerCaseSearchTerm = searchTermArea.toLowerCase();
    return apply.rol.toLowerCase().includes(lowerCaseSearchTerm);
  });
  // **********************************************
  const filteredCities =
    selectedCountry && cityes[selectedCountry.id]
      ? // Si hay un país seleccionado y hay ciudades para ese país
        cityes[selectedCountry.id].filter((city) => {
          const lowerCaseSearchTerm = (searchTermCity ?? "").toLowerCase();

          // Protección robusta para el objeto city y su propiedad 'name'
          const cityNameValue = city?.name ?? "";

          return cityNameValue.toLowerCase().includes(lowerCaseSearchTerm);
        })
      : [];
  //filtro de country y citys
  const filteredCountry = countries.filter((count) => {
    console.log("--- DEBUGGING searchTermCountry en Línea 153 ---");
    console.log("Valor de searchTermCountry:", searchTermCountry);
    console.log("Tipo de searchTermCountry:", typeof searchTermCountry);
    console.log("-------------------------------------------");
    // Aseguramos que searchTermCountry es un string antes de toLowerCase
    // (Si la línea 151 es esta, ya debería estar manejado con el String() en los setters)
    const lowerCaseSearchTerm = (searchTermCountry ?? "").toLowerCase();

    // Protección para 'count' (si un elemento del array es null/undefined)
    // y para 'count.id' / 'count.name'
    // *** CAMBIO: Usamos String() para asegurar que sean strings ***
    const idValue = String(count?.id ?? ""); // Esto convierte cualquier valor a su representación de string
    const nameValue = String(count?.name ?? ""); // Esto convierte cualquier valor a su representación de string

    // Usamos || (OR lógico) para buscar por ID o por Nombre
    return (
      idValue.toLowerCase().includes(lowerCaseSearchTerm) ||
      nameValue.toLowerCase().includes(lowerCaseSearchTerm)
    );
  });

  const handleSearchChangeCountry = (e) => {
    const value = e.target.value;
    setSearchTermCountry(value);

    // IMPORTANTE: Resetea el país seleccionado cuando el usuario empieza a escribir.
    // Esto es crucial para que el sistema entienda que se está buscando un nuevo país.
    setSelectedCountry(null);

    // Muestra siempre el dropdown si hay algo escrito, o si el input está en foco.
    // La función onFocus ya se encarga de abrirlo, pero esto ayuda a mantenerlo abierto
    // mientras el usuario teclea.
    setShowDropdownCountry(true); // O value.length > 0 si solo quieres que se muestre si hay texto
  };
  const handleInputFocusCountry = () => {
    setShowDropdownCountry(true);

    // Si ya hay un país seleccionado (es decir, selectedCountry no es null)
    // Y el texto actual en el input (searchTermCountry) no es igual al nombre del país seleccionado
    if (selectedCountry && searchTermCountry !== selectedCountry.name) {
      // Entonces, actualiza el estado del input (searchTermCountry)
      // con el nombre del país seleccionado.
      // Usamos String() para asegurar que siempre sea un string, como hemos estado haciendo.
      setSearchTermCountry(String(selectedCountry.name ?? ""));
    }
  };

  // --- NUEVAS FUNCIONES ADAPTADAS para Área de Aplicación ---

  const handleSearchChangeArea = (e) => {
    setSearchTermArea(e.target.value);
    setShowDropdownArea(e.target.value.length > 0);
  };
  const handleInputFocusArea = () => {
    setShowDropdownArea(true);
    if (
      selectedCountry &&
      searchTermCountry !== countries.find((a) => a.id === selectedCountry)?.id
    ) {
      const foundCountry = countries.find((a) => a.id === selectedCountry);
      if (foundCountry) {
        setSearchTermCountry(foundCountry.id);
      }
    }
    // Si ya hay un rol seleccionado y el searchTermArea no es igual al rol,
    // lo rellena con el nombre del rol completo al enfocar.
    if (
      selectedAreaRol &&
      searchTermArea !== options.find((a) => a.rol === selectedAreaRol)?.rol
    ) {
      const foundArea = options.find((a) => a.rol === selectedAreaRol);
      if (foundArea) {
        setSearchTermArea(foundArea.rol);
      }
    }
  };

  const filteredCountryCodes = countryCodes.filter((country) => {
    const lowerCaseSearchTerm = searchTerm.toLowerCase();
    return (
      country.code.toLowerCase().includes(lowerCaseSearchTerm) ||
      country.name.toLowerCase().includes(lowerCaseSearchTerm)
    );
  });

  // Maneja la selección de una opción del menú
  const handleOptionClick = (country) => {
    // 'country' DEBE ser el objeto { code: '...', name: '...' }
    // Añadimos una verificación para asegurarnos de que 'country' no es undefined
    if (country && country.code && country.name) {
      setCountryCode(country.code);
      setSearchTerm(`${country.code} (${country.name})`);
      setShowDropdown(false);
    } else {
      console.error(
        "Error: 'country' o sus propiedades son indefinidas en handleOptionClick",
        country
      );
      // Podrías resetear el searchTerm o manejar el error de otra forma si lo deseas
      setSearchTerm("");
      setCountryCode("");
      setShowDropdown(false);
    }
  };
  const handleOptionClickCountry = (country) => {
    setSearchTermCountry(String(country?.name ?? ""));
    setSelectedCountry(country); // ¡Guarda el objeto país completo!
    setSelectedCity(null); // ¡Importante! Reinicia la ciudad seleccionada al cambiar de país
    setSearchTermCity(""); // Limpia el término de búsqueda de ciudad
    setShowDropdownCountry(false);
  };
  // Maneja el cambio en el campo de búsqueda
  const handleSearchChange = (e) => {
    setSearchTerm(e.target.value);
    // Mostrar dropdown si hay algo escrito O si el input no estaba vacío y ahora tiene foco.
    // Esto asegura que el dropdown se muestre al escribir.
    if (e.target.value.length > 0) {
      setShowDropdown(true);
    } else {
      // Si el input se vacía, oculta el dropdown
      setShowDropdown(false);
    }
  };

  // Maneja el foco en el input para mostrar el dropdown

  const handleInputFocus = () => {
    // Siempre muestra el dropdown cuando el input de código recibe foco
    setShowDropdown(true);

    // Si ya hay un país seleccionado y el searchTerm no tiene el formato completo,
    // lo rellena con el formato completo al enfocar.
    if (countryCode && !searchTerm.includes("(")) {
      const selectedCountry = countryCodes.find((c) => c.code === countryCode);
      if (selectedCountry) {
        setSearchTerm(`${selectedCountry.code} (${selectedCountry.name})`);
      }
    }
  };
  const handleOptionClickCity = (city) => {
    // ¡CAMBIO AQUÍ! Asegura que city.name siempre se convierta a string
    setSearchTermCity(String(city?.name ?? ""));
    setSelectedCity(city);
    setShowDropdownCity(false);
  };
  const handleInputFocusCity = () => {
    setShowDropdownCity(true);
    if (selectedCity && searchTermCity !== selectedCity.name) {
      setSearchTermCity(selectedCity.name);
    }
  };
  const handleSearchChangeCity = (e) => {
    const value = e.target.value;
    setSearchTermCity(value);
    setShowDropdownCity(value.length > 0);
  };

  // Hook para cerrar el dropdown al hacer clic fuera

  useEffect(() => {
    const handleClickOutside = (event) => {
      if (dropdownRef.current && !dropdownRef.current.contains(event.target)) {
        setShowDropdown(false);
        // Cuando se hace clic fuera, si hay un código de país seleccionado,
        // asegura que el input muestre el formato completo.
        if (countryCode) {
          const selectedCountry = countryCodes.find(
            (c) => c.code === countryCode
          );
          if (selectedCountry) {
            setSearchTerm(`${selectedCountry.code} (${selectedCountry.name})`);
          }
        } else {
          setSearchTerm(""); // Si no hay país seleccionado, vacía el input.
        }
      }
      if (
        dropdownRefArea.current &&
        !dropdownRefArea.current.contains(event.target)
      ) {
        setShowDropdownArea(false);
        // Lógica para restaurar el searchTerm si había un área seleccionada
        if (selectedAreaRol) {
          // Usamos selectedAreaRol
          const foundArea = options.find((a) => a.rol === selectedAreaRol); // Aquí se usa 'areasToApply'
          if (foundArea) {
            setSearchTermArea(foundArea.rol);
          }
        } else {
          setSearchTermArea("");
        }
      }
      // Verifica si el clic NO está dentro del dropdown NI dentro del input
      if (
        dropdownRefCountry.current &&
        !dropdownRefCountry.current.contains(event.target) &&
        inputRefCountry.current &&
        !inputRefCountry.current.contains(event.target) // <--- NUEVA CONDICIÓN
      ) {
        setShowDropdownCountry(false);

        if (selectedCountry) {
          setSearchTermCountry(String(selectedCountry.name ?? ""));
        } else {
          setSearchTermCountry("");
        }
      }
      // ...
    };

    document.addEventListener("mousedown", handleClickOutside, true);

    return () => {
      document.removeEventListener("mousedown", handleClickOutside, true);
    };
  }, [
    dropdownRef,
    countryCode,
    countryCodes,
    dropdownRefArea,
    selectedAreaRol,
    options,
    selectedCountry,
    selectedCity,
  ]); // 'countryCodes' se agrega a las dependencias si se usa dentro del efecto

  const handleOptionClickArea = (area) => {
    // 'area' es un objeto { rol: '...' }
    if (area && area.rol) {
      setSelectedAreaRol(area.rol); // Guardas el 'rol' como valor final
      setSearchTermArea(area.rol); // Muestras el 'rol' en el input
      setShowDropdownArea(false);
    } else {
      console.error(
        "Error: 'area' o su propiedad 'rol' son indefinidas en handleOptionClickArea",
        area
      );
      setSearchTermArea("");
      setSelectedAreaRol("");
      setShowDropdownArea(false);
    }
  };
  const HandleNavigateViewReferal = () => {
    navigate("/viewreferidos");
  };
  // Función para limpiar todos los estados del formulario
  const onClose = useCallback(() => {
    setFirstName("");
    setLastName("");
    setEmail("");
    setCountryCode("");
    setPhone("");
    setReferralId("");
    setPreviousWorkExperience("");
    setSelectedCity("");
    setSelectedCountry("");
    setComents("");
    setCvFile(null);
    setSelectedAreaRol("");
    // No necesitas limpiar estados de alerta aquí con SweetAlert2
  }, []);

  // Efecto para crear y revocar la URL de la vista previa cuando cvFile cambia
  useEffect(() => {
    if (cvFile) {
      const url = URL.createObjectURL(cvFile);
      setFilePreviewUrl(url);
      return () => URL.revokeObjectURL(url);
    } else {
      setFilePreviewUrl(null);
    }
  }, [cvFile]);

  // --- Manejadores de Drag and Drop (uso de useCallback) ---
  const handleDragEnter = useCallback((e) => {
    e.preventDefault();
    e.stopPropagation();
    setIsDragging(true);
  }, []);

  const handleDragLeave = useCallback((e) => {
    e.preventDefault();
    e.stopPropagation();
    setIsDragging(false);
  }, []);

  const handleDragOver = useCallback((e) => {
    e.preventDefault();
    e.stopPropagation();
    setIsDragging(true);
  }, []);

  const handleDrop = useCallback((e) => {
    e.preventDefault();
    e.stopPropagation();
    setIsDragging(false);

    const files = e.dataTransfer.files;
    if (files && files.length > 0) {
      const file = files[0];
      if (
        file.type === "application/pdf" ||
        file.type === "application/msword" ||
        file.type ===
          "application/vnd.openxmlformats-officedocument.wordprocessingml.document"
      ) {
        setCvFile(file);
        // Muestra SweetAlert2 para éxito en la carga de archivo (opcional)
        Swal.fire({
          icon: "success",
          title: "¡Uploaded file!",
          text: `"${file.name}" loaded correctly.`,
          showConfirmButton: false,
          timer: 2000,
          timerProgressBar: true,
          customClass: {
            popup: "swal2-custom-success-popup", // Clase personalizada para el color
          },
        });
      } else {
        Swal.fire({
          icon: "error",
          title: "Invalid file type",
          text: "Please upload a PDF file.",
          confirmButtonColor: "#d33",
        });
        setCvFile(null); // Asegurarse de que no se guarda un archivo incorrecto
      }
    }
  }, []);

  // --- Manejador para el input de archivo (uso de useCallback) ---
  const handleFileInputChange = useCallback((e) => {
    const files = e.target.files;
    if (files && files.length > 0) {
      const file = files[0];
      if (
        file.type === "application/pdf" ||
        file.type === "application/msword" ||
        file.type ===
          "application/vnd.openxmlformats-officedocument.wordprocessingml.document"
      ) {
        setCvFile(file);
        // Muestra SweetAlert2 para éxito en la carga de archivo (opcional)
        Swal.fire({
          icon: "success",
          title: "File uploaded!", // Changed to English
          text: `"${file.name}" uploaded successfully.`, // Changed to English
          showConfirmButton: false,
          timer: 2000,
          timerProgressBar: true,
          customClass: {
            popup: "swal2-custom-success-popup",
          },
        });
      } else {
        Swal.fire({
          icon: "error",
          title: "Invalid file type", // Changed to English
          text: "Please select a valid PDF, DOC, or DOCX file.", // Changed to English
          confirmButtonColor: "#d33",
        });
        setCvFile(null); // Limpiar el archivo si el tipo es incorrecto
        e.target.value = ""; // Limpiar el input file para permitir la misma selección si se intenta de nuevo
      }
    } else {
      setCvFile(null);
      console.log("Selección de archivo cancelada o vacía");
    }
  }, []);

  // Función para simular un clic en el input de archivo oculto (uso de useCallback)
  const openFileExplorer = useCallback(() => {
    fileInputRef.current.click();
  }, []);

  // --- Lógica de Manejo de Ciudades y Países (uso de useCallback) ---

  // Efecto para actualizar las ciudades disponibles cuando cambia el país
  useEffect(() => {
    if (selectedCountry) {
      setAvailableCities(cityes[selectedCountry] || []);
      setFilteredCities(cityes[selectedCountry] || []);
    } else {
      setAvailableCities([]);
      setFilteredCities([]);
    }
  }, [selectedCountry]);

  // Efecto para filtrar ciudades según el término de búsqueda
  useEffect(() => {
    if (searchTerm) {
      setFilteredCities(
        availableCities.filter((city) =>
          city.name.toLowerCase().includes(searchTerm.toLowerCase())
        )
      );
    } else {
      setFilteredCities(availableCities);
    }
  }, [searchTerm, availableCities]);

  // --- Manejador del Envío del Formulario (uso de useCallback) ---
  const handleSubmit = useCallback(
    async (e) => {
      e.preventDefault();

      // Simple validación de todos los campos

      const areAllFieldsEmpty =
        !firstName.trim() &&
        !lastName.trim() &&
        !email.trim() &&
        !countryCode && // Para select o campo no de texto
        !phone.trim() &&
        !selectedAreaRol && // Para select o campo no de texto
        !referralId.trim() &&
        !previousWorkExperience && // Para select o campo no de texto
        !selectedCountry && // Para objeto de país
        !selectedCity && // Para objeto de ciudad
        !cvFile && // Para archivo
        !coments;

      if (areAllFieldsEmpty) {
        Swal.fire({
          icon: "warning",
          title: "All Fields Missing",
          text: "Please fill out all the required fields.",
          confirmButtonColor: "#d33",
        });
        return; // Detiene la ejecución si todos los campos están vacíos
      }
      // --- FIN DE LA NUEVA VERIFICACIÓN ---

      // Si no todos los campos están vacíos, procedemos con las alertas individuales
      // para encontrar el primer campo que falta.

      if (!firstName.trim()) {
        Swal.fire({
          icon: "warning",
          title: "Incomplete Field",
          text: "Please enter your first name.",
          confirmButtonColor: "#d33",
        });
        return;
      }

      if (!lastName.trim()) {
        Swal.fire({
          icon: "warning",
          title: "Incomplete Field",
          text: "Please enter your last name.",
          confirmButtonColor: "#d33",
        });
        return;
      }

      if (!email.trim()) {
        Swal.fire({
          icon: "warning",
          title: "Incomplete Field",
          text: "Please enter your email address.",
          confirmButtonColor: "#d33",
        });
        return;
      }

      if (!countryCode) {
        Swal.fire({
          icon: "warning",
          title: "Incomplete Field",
          text: "Please select your phone's country code.",
          confirmButtonColor: "#d33",
        });
        return;
      }

      if (!phone.trim()) {
        Swal.fire({
          icon: "warning",
          title: "Incomplete Field",
          text: "Please enter your phone number.",
          confirmButtonColor: "#d33",
        });
        return;
      }

      if (!selectedAreaRol) {
        Swal.fire({
          icon: "warning",
          title: "Incomplete Field",
          text: "Please select the area you are applying for.",
          confirmButtonColor: "#d33",
        });
        return;
      }

      if (!referralId.trim()) {
        Swal.fire({
          icon: "warning",
          title: "Incomplete Field",
          text: "Please enter the referral ID.",
          confirmButtonColor: "#d33",
        });
        return;
      }

      if (!previousWorkExperience) {
        Swal.fire({
          icon: "warning",
          title: "Incomplete Field",
          text: "Please indicate your previous work experience.",
          confirmButtonColor: "#d33",
        });
        return;
      }

      if (!selectedCountry) {
        Swal.fire({
          icon: "warning",
          title: "Incomplete Field",
          text: "Please select your country of residence.",
          confirmButtonColor: "#d33",
        });
        return;
      }

      if (!selectedCity) {
        Swal.fire({
          icon: "warning",
          title: "Incomplete Field",
          text: "Please select your city of residence.",
          confirmButtonColor: "#d33",
        });
        return;
      }

      if (!cvFile) {
        Swal.fire({
          icon: "warning",
          title: "Incomplete Field",
          text: "Please upload your CV file.",
          confirmButtonColor: "#d33",
        });
        return;
      }
      if (!coments) {
        Swal.fire({
          icon: "warning",
          title: "Incomplete Field",
          text: "Please upload your comments.",
          confirmButtonColor: "#d33",
        });
        return;
      }

      console.log({
        firstName,
        lastName,
        email,
        countryCode,
        phone,
        selectedAreaRol,
        referralId,
        previousWorkExperience,
        selectedCountry,
        selectedCity,
        cvFile,
        coments,
      });

      // Simula el envío a una API
      try {
        // Aquí iría tu llamada a la API (por ejemplo, con fetch o axios)
        // const response = await fetch('/api/submitReferral', { ... });
        // if (!response.ok) throw new Error('Error en el servidor');

        Swal.fire({
          icon: "success",
          title: "Form Submitted!", // Changed to English
          text: "Your referral has been successfully created.", // Changed to English
          confirmButtonText: "OK", // Changed to English
          confirmButtonColor: "rgb(220,112,56)",
          customClass: {
            popup: "swal2-custom-success-popup",
          },
        }).then(() => {
          onClose(); // Limpiar el formulario después de que el usuario cierre la alerta de éxito
        });
      } catch (error) {
        console.error("Error al enviar el formulario:", error);
        Swal.fire({
          icon: "error",
          title: "Error al enviar",
          text: "Hubo un error al enviar el formulario. Por favor, inténtalo de nuevo.",
          confirmButtonColor: "#d33",
        });
      }
    },
    [
      firstName,
      lastName,
      email,
      countryCode,
      phone,
      selectedAreaRol,
      referralId,
      previousWorkExperience,
      selectedCountry,
      selectedCity,
      cvFile,
      coments,
      onClose,
    ]
  );

  const countryCodeSelectClasses = `outlined-input-container select-variant country-code-select ${
    showDropdown ? "is-open" : ""
  }`;
  return (
    <div className="form-modal-overlay">
      {/* **La alerta de Bootstrap ya no es necesaria aquí** */}
      {/* {showAlert && (
                <div className={`alert alert-dismissible fade show ${alertType} bootstrap-alert-fixed`} role="alert">
                    {alertMessage}
                    <button type="button" className="btn-close" data-bs-dismiss="alert" aria-label="Close" onClick={() => setShowAlert(false)}></button>
                </div>
            )} */}

      <div className="form-modal-content">
        <div className="form-header">
          <h2>
            Create <font color="#27b9d1">New Referral</font>
          </h2>
          <img className="flechass" src={flechas} alt=""></img>
          <img src={lofoform} alt="logo del formulario"></img>
        </div>

        <form onSubmit={handleSubmit} className="referral-form-grid" noValidate>
          {/* Panel Izquierdo: Sección de Carga de CV */}
          <div className="form-left-panel">
            <div
              className="cv-upload-area"
              style={{
                backgroundColor: isDragging ? "#f0f8ff" : "#fff",
                transition: "all 0.3s ease-in-out",
              }}
              onDragEnter={handleDragEnter}
              onDragLeave={handleDragLeave}
              onDragOver={handleDragOver}
              onDrop={handleDrop}
            >
              <input
                type="file"
                id="cvUploadInput"
                accept=".pdf"
                onChange={handleFileInputChange}
                style={{ display: "none" }}
                ref={fileInputRef}
              />

              {cvFile ? (
                <div className="file-display-container">
                  <p
                    style={{
                      marginTop: "10px",
                      fontWeight: "bold",
                      fontSize: "10px",
                    }}
                  >
                    Selected file: {cvFile.name}
                  </p>

                  {filePreviewUrl && cvFile.type === "application/pdf" && (
                    <div style={{ marginTop: "20px" }}>
                      <div style={{ height: "250px", overflow: "hidden" }}>
                        <iframe
                          src={filePreviewUrl}
                          title="Vista previa del CV"
                          width="100%"
                          height="100%"
                          style={{ border: "none" }}
                        ></iframe>
                      </div>
                      <button
                        type="button"
                        onClick={() => {
                          setCvFile(null);
                          setFilePreviewUrl(null);
                          if (fileInputRef.current)
                            fileInputRef.current.value = "";
                        }}
                        style={{
                          marginTop: "10px",
                          padding: "8px 15px",
                          backgroundColor: "rgb(48, 192, 209)",
                          color: "white",
                          border: "none",
                          borderRadius: "4px",
                          cursor: "pointer",
                        }}
                      >
                        Delete File
                      </button>
                    </div>
                  )}
                </div>
              ) : (
                <div className="file-upload-prompt-container">
                  <div
                    onClick={openFileExplorer}
                    className="cloud-icon-container"
                  >
                    <svg
                      className="cloud-icon"
                      viewBox="0 0 24 24"
                      fill="currentColor"
                    >
                      <path d="M18.3 12.3c-.6-.7-1.5-1-2.4-1.1h-.2c-.1-.7-.4-1.3-.8-1.9-.5-.6-1.1-1-1.7-1.3s-1.4-.5-2.1-.5c-1.1 0-2.1.3-3 .9-.9.6-1.6 1.3-2 2.3-.4.9-.6 1.9-.6 2.9v.3h-.1c-1.3 0-2.3.4-3.1 1.2s-1.2 1.9-1.2 3.1c0 1.2.4 2.2 1.2 3s1.9 1.2 3.1 1.2h12.5c1.7 0 3.2-.6 4.3-1.8s1.8-2.6 1.8-4.3c0-1.7-.6-3.2-1.8-4.3s-2.6-1.8-4.3-1.8zM18 18H6c-.8 0-1.5-.3-2-.8s-.8-1.2-.8-2c0-.8.3-1.5.8-2s1.2-.8 2-.8h.5l.3-.8c.4-1.1 1.1-2 2.1-2.6s2.2-.9 3.4-.9c.7 0 1.4.1 2.1.4s1.3.7 1.8 1.2c.5.5.9 1.1 1.2 1.8s.4 1.4.4 2.1h.5c.8 0 1.5.3 2 .8s-.8 1.2-.8 2c0 .8-.3 1.5-.8 2s-1.2-.8-2 .8z" />
                    </svg>
                  </div>
                  <h3 id="h3">Upload Resume</h3>
                  <p id="p">
                    Drag and drop your file here or{" "}
                    <label htmlFor="cvUploadInput" className="click-here-label">
                      Click Here
                    </label>{" "}
                    to upload a PDF.
                  </p>
                </div>
              )}
            </div>
          </div>

          {/* Panel Derecho: Campos del Formulario */}
          <div className="form-right-panel">
            {/* Fila 1: First Name y Last Name */}
            <div className="form-row">
              <div className="outlined-input-container">
                <input
                  type="text"
                  id="firstName"
                  placeholder="First Name"
                  value={firstName}
                  onChange={(e) => setFirstName(e.target.value)}
                  required
                />
                <fieldset className="input-outline">
                  <legend className="input-legend">
                    <span>First Name*</span>
                  </legend>
                </fieldset>
              </div>
              <div className="outlined-input-container">
                <input
                  type="text"
                  id="lastName"
                  placeholder="Last Name"
                  value={lastName}
                  onChange={(e) => setLastName(e.target.value)}
                  required
                />
                <fieldset className="input-outline">
                  <legend className="input-legend">
                    <span>Last Name*</span>
                  </legend>
                </fieldset>
              </div>
            </div>

            {/* Fila 2: Email */}
            <div className="form-row">
              <div className="outlined-input-container full-width">
                <input
                  type="email"
                  id="email"
                  placeholder="Email"
                  value={email}
                  onChange={(e) => setEmail(e.target.value)}
                  required
                  // pattern='^[^@]+@[^@]+\.[^@]+$'
                />
                <fieldset className="input-outline">
                  <legend className="input-legend">
                    <span>Email*</span>
                  </legend>
                </fieldset>
              </div>
            </div>

            {/* Fila 3: Phone Code y Phone Number */}

            <div className="form-row phone-section">
              <div className={countryCodeSelectClasses} ref={dropdownRef}>
                <input
                  type="text"
                  id="countryCodeInput"
                  value={searchTerm}
                  onChange={handleSearchChange}
                  onFocus={handleInputFocus} // Asegúrate de que esto está en el input
                  placeholder="Code"
                  required
                  className="custom-country-code-input"
                />
                <fieldset className="input-outline">
                  <legend className="input-legend">
                    <span>Code*</span>
                  </legend>
                </fieldset>
                {/* Menú desplegable de opciones */}
                {showDropdown && (
                  <ul className="custom-dropdown-menu">
                    {filteredCountryCodes.length > 0 ? (
                      filteredCountryCodes.map((country) => (
                        <li
                          key={country.code}
                          onClick={() => handleOptionClick(country)}
                          className="custom-dropdown-item"
                        >
                          {`${country.code} (${country.name})`}
                        </li>
                      ))
                    ) : (
                      <li className="custom-dropdown-no-results">
                        No results found
                      </li>
                    )}
                  </ul>
                )}
              </div>
              <div className="outlined-input-container phone-input">
                <input
                  type="tel"
                  id="phone"
                  value={phone}
                  onChange={(e) => setPhone(e.target.value)}
                  placeholder="e.g. 123456789"
                  required
                />
                <fieldset className="input-outline">
                  <legend className="input-legend">
                    <span>Phone*</span>
                  </legend>
                </fieldset>
              </div>
            </div>

            {/* Fila 4: Job Request y Referral ID */}
            <div className="form-row">
              <div
                className={`outlined-input-container select-variant country-code-select ${
                  showDropdownArea ? "is-open" : ""
                }`}
                ref={dropdownRefArea}
              >
                <input
                  type="text"
                  id="areaApplyInput"
                  value={searchTermArea}
                  onChange={handleSearchChangeArea}
                  onFocus={handleInputFocusArea}
                  placeholder="Select Area"
                  required
                  // Usa la misma clase de input personalizada
                  className="custom-country-code-input"
                />
                <fieldset className="input-outline">
                  <legend className="input-legend">
                    <span>Area*</span>
                  </legend>
                </fieldset>

                {showDropdownArea && (
                  <ul className="custom-dropdown-menu">
                    {filteredAreaApply.length > 0 ? (
                      filteredAreaApply.map(
                        (
                          area,
                          index // Mapea 'filteredAreas'
                        ) => (
                          <li
                            key={area.rol || index} // Usa area.rol como key si es único, si no, index
                            onClick={() => handleOptionClickArea(area)}
                            className="custom-dropdown-item"
                          >
                            {area.rol} {/* Muestra el 'rol' */}
                          </li>
                        )
                      )
                    ) : (
                      <li className="custom-dropdown-no-results">
                        No areas found
                      </li>
                    )}
                  </ul>
                )}
              </div>
              <div className="outlined-input-container">
                <input
                  type="text"
                  id="referralId"
                  placeholder="Referral ID"
                  value={referralId}
                  onChange={(e) => setReferralId(e.target.value)}
                  required
                />
                <fieldset className="input-outline">
                  <legend className="input-legend">
                    <span>Referral ID*</span>
                  </legend>
                </fieldset>
              </div>
            </div>

            {/* Sección: Previous work experience? (Radio Buttons) */}
            <div className="previous-work-experience-section">
              <p>Previous work experience?</p>
              <div className="radio-group">
                <input
                  type="radio"
                  id="workExpYes"
                  name="previousWorkExperience"
                  value="yes"
                  checked={previousWorkExperience === "yes"}
                  onChange={(e) => setPreviousWorkExperience(e.target.value)}
                  required
                />
                <label htmlFor="workExpYes">Yes</label>
                <input
                  type="radio"
                  id="workExpNo"
                  name="previousWorkExperience"
                  value="no"
                  checked={previousWorkExperience === "no"}
                  onChange={(e) => setPreviousWorkExperience(e.target.value)}
                  required
                />
                <label htmlFor="workExpNo">No</label>
              </div>
            </div>

            {/* Título de la Sección: Other Details */}
            <h3 className="section-title">Other Details</h3>

            {/* Fila 5: Country y City */}
            <div className="country form-row">
              <div
                className={`outlined-input-container select-variant country-code-select ${
                  showDropdownCountry ? "is-open" : ""
                }`}
                ref={dropdownRefCountry}
              >
                <input
                  type="text"
                  id="countryInput"
                  ref={inputRefCountry} // ID único para este input
                  value={searchTermCountry}
                  onChange={handleSearchChangeCountry}
                  onFocus={handleInputFocusCountry}
                  placeholder="Select Country"
                  required
                  className="custom-country-code-input"
                />

                <fieldset className="input-outline">
                  <legend className="input-legend">
                    <span>Country*</span>
                  </legend>
                </fieldset>

                {showDropdownCountry && (
                  <ul className="custom-dropdown-menu">
                    {" "}
                    {/* Clases de estilo de dropdown reutilizadas */}
                    {filteredCountry.length > 0 ? (
                      filteredCountry.map((country, index) => (
                        <li
                          key={country.id || index} // Usa un ID único como key
                          onClick={() => handleOptionClickCountry(country)}
                          className="custom-dropdown-item"
                        >
                          {country.name} {/* Muestra el nombre del país */}
                        </li>
                      ))
                    ) : (
                      <li className="custom-dropdown-no-results">
                        No countries found
                      </li>
                    )}
                  </ul>
                )}
              </div>
              {selectedCountry && ( // Solo muestra el campo de ciudad si hay un país seleccionado
                <div className="form-row">
                  <div
                    className={`outlined-input-container select-variant country-code-select ${
                      showDropdownCity ? "is-open" : ""
                    }`}
                    ref={dropdownRefCity}
                  >
                    <input
                      type="text"
                      id="cityInput"
                      value={searchTermCity}
                      onChange={handleSearchChangeCity}
                      onFocus={handleInputFocusCity}
                      placeholder="Select City"
                      required
                      className="custom-country-code-input"
                      // Deshabilita el input si no hay un país seleccionado
                      disabled={!selectedCountry}
                    />
                    <fieldset className="input-outline">
                      <legend className="input-legend">
                        <span>City*</span>
                      </legend>
                    </fieldset>
                    {showDropdownCity && (
                      <ul
                        className="custom-dropdown-menu"
                        onMouseDown={(e) => e.stopPropagation()}
                      >
                        {filteredCities.length > 0 ? (
                          filteredCities.map((city, index) => (
                            <li
                              key={city.id || index}
                              onClick={() => handleOptionClickCity(city)}
                              className="custom-dropdown-item"
                            >
                              {city.name}
                            </li>
                          ))
                        ) : (
                          <li className="custom-dropdown-no-results">
                            No cities found
                          </li>
                        )}
                      </ul>
                    )}
                  </div>
                </div>
              )}
            </div>
            {/* Fila 6: Comentarios (Textarea) */}
            <div className="form-row">
              <div className="outlined-input-container full-width comments-textarea-wrapper">
                <textarea
                  id="coments"
                  placeholder="Comments"
                  value={coments}
                  onChange={(e) => setComents(e.target.value)}
                  rows="10"
                ></textarea>
                <fieldset className="input-outline">
                  <legend className="input-legend">
                    <span>Comments*</span>
                  </legend>
                </fieldset>
              </div>
            </div>
          </div>
          {/* Botones */}
          <div className="form-footer">
            <button
              onClick={HandleNavigateViewReferal}
              type="button"
              className="btn-cancel"
            >
              Cancel
            </button>
          </div>
          <div className="form-footer2">
            <button type="submit" className="btn-submit">
              Submit
            </button>
          </div>
        </form>
      </div>
    </div>
  );
}
export default FormReferidos;

Codigo Css:



/* Contenedor del modal: crea un fondo oscuro que cubre toda la pantalla */
.form-modal-overlay {
    position: fixed; 
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background-color: rgba(48, 192, 209, 0.2);
    display: flex; 
    justify-content: center;
    align-items: center;
    z-index: 1000; 
}

/* Contenido principal del modal (el cuadro blanco del formulario) */
.form-modal-content {
    background-color: #fff; 
    border-radius: 8px; 
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.2); 
    width: 90%; 
    max-width: 900px;
    max-height: 90vh;
    display: flex;
    flex-direction: column;
    overflow: hidden; 
}

/* Encabezado del Formulario dentro del modal */
.form-header {
    display: flex;
    justify-content: space-between; 
    align-items: center;
    padding: 15px 25px; 
    border-bottom: 1px solid #eee; 
}

.form-header h2 {
    margin: 0; 
    font-size: 1.5em;
    
}

/* .close-button {
    background: none; 
    border: none; 
    font-size: 1.5em;
    cursor: pointer; 
    color: #888; 
    transition: color 0.2s ease; 
} */

/* .close-button:hover {
    color: #333; 
} */

/* Layout principal del formulario: utiliza CSS Grid para 2 columnas (CV y campos) */
.referral-form-grid {
    display: grid;
    grid-template-columns: 1fr 2fr; /* Columna izquierda (CV) es 1 parte, derecha (campos) es 2 partes */
    gap: 30px; /* Espacio entre las dos columnas principales */
    padding: 25px; /* Espaciado interno general */
    overflow-y: auto; /* Permite scroll vertical si el contenido del formulario es demasiado largo */
}

/* Panel Izquierdo: Área de Carga de CV */
.form-left-panel {
    display: flex;
    flex-direction: column;
    align-items: center; 
    justify-content: center; 
    padding: 20px;
    border: 2px dashed #ccc;
    border-radius: 8px; 
    text-align: center;
    height: fit-content; 
}


input::placeholder{
font-size: 14px;
}
select{
    font-size: 10px;
}

img{
    width:150px ;
    
}


.cv-upload-area .cloud-icon-container {
    color: #ff7f50; 
    font-size: 4em; 
    margin-bottom: 15px;
    width: 60px;
    height: 250px;
    justify-content: center;
    align-items: center;
    display: flex;
   
    
}
.cloud-icon-container{
margin-left: 90px;
position: relative;
top: 100px;
left: -6px;
}
.h22{
    font-size: 5px;
}
.flechass{
    transform: rotate(290deg);
    width: 30px;
    position: relative;
    top: 15px;
    right: 210px;
}
.cv-upload-area h3 {
    margin: 0 0 10px 0;
    color: #333;
    font-size: 18px;
}

.cv-upload-area p {
    font-size: 0.9em;
    color: #666;
    line-height: 1.5;
}

.cv-upload-area .click-here-label {
    color: #007bff; 
    cursor: pointer;
    text-decoration: underline; 
}

/* Panel Derecho: Contenedor de los campos del formulario */
.form-right-panel {
    display: flex;
    flex-direction: column;
    gap: 20px; 
}

/* Fila de campos: utiliza flexbox para organizar los campos horizontalmente */
.form-row {
    display: flex;
    gap: 15px; 
    flex-wrap: wrap; 
}

/* Ajuste de ancho para los campos dentro de una fila (ocupan la mitad del ancho disponible) */
.form-row .outlined-input-container {
    flex: 1 1 calc(50% - 7.5px); 
    min-width: 150px;
}

/* Campo que ocupa todo el ancho de la fila (ej. Email) */
.form-row .full-width {
    flex: 1 1 100%;
}

/* Ajustes específicos para la sección de código de país y teléfono */
.form-row.phone-section .country-code-select {
    flex: 0 0 200px; 
    min-width: unset; 
}

.form-row.phone-section .phone-input {
    flex: 1;
    min-width: 130px;
}

/* Sección de radio buttons "Previous work experience?" */
.previous-work-experience-section {
    margin-top: 5px;
    padding-top: 15px;
    border-top: 1px solid #eee; 
}

.previous-work-experience-section p {
    font-weight: 600;
    margin-bottom: 10px;
    color: #333;
}

.radio-group {
    display: flex;
    gap: 20px; 
}

.radio-group input[type="radio"] {
    margin-right: 5px; 
}

/* Títulos de sección (ej. "Other Details") */
.section-title {
    margin-top: 5px;
    margin-bottom: 15px;
    font-size: 1.2em;
    color: #333;
    border-bottom: 1px solid #eee;
    padding-bottom: 5px;
}

/* Pie del formulario con botones de acción */
.form-footer {
 
    display: flex;
    justify-content: flex-start; 
    padding: 20px 25px;
    border-top: 1px solid #eee; 
    width: fit-content;
    background-color: #fbfbfb; 
}
.form-footer2 {
    display: flex;
    justify-content: flex-end; 
   margin-left: 380px;
    padding: 20px 25px;
    border-top: 1px solid #eee; 
    width: fit-content;
    background-color: #fbfbfb; 
}



/* --- Estilos para los Campos Delineados (Outlined Inputs) --- */

.outlined-input-container {
    position: relative;
    height: 60px; 
    border-radius: 4px;
    box-sizing: border-box; 
    margin-bottom: 5px; 
}

/* Estilos base para input, textarea y select */
.outlined-input-container input,
.outlined-input-container textarea,
.outlined-input-container select {
  width: 100%;
  height: 100%;
  padding: 16px 12px 0; 
  border: none;
  background-color: transparent; 
  font-size: 1em;
  color: #666;
  box-sizing: border-box;
  outline: none; 
  position: relative;
  z-index: 1; 
  resize: vertical; 

  
  font-size: 14px;
  top: 4px;

}
.country{
    margin-top: -30px;
}
/* CustomTextareaStyles.css */

/* --- Contenedor Principal: .comments-textarea-wrapper --- */
/* Ahora, todas las reglas que sigan se aplicarán SÓLO a este campo de comentarios */
.comments-textarea-wrapper { 
    position: relative; /* Crucial para posicionar el fieldset */
    margin-bottom: 20px;
    width: 100%;
    min-height: 150px; /* ¡Ajusta esta altura mínima según lo necesites! */
}

/* --- Estilos del Textarea en sí (textarea#coments) --- */
textarea#coments { 
    width: 100%;
    height: 100%; /* Ocupa la altura de su contenedor padre */
    padding: 26px 17px 10px 20px; 
    border: none;
    background: transparent;
    font-size: 16px;
    color: #333;
    outline: none;
    box-sizing: border-box;
    resize: vertical;
    overflow-y: auto;
    border-radius: 5px; 
    transition: all 0.3s ease-in-out;
}

/* --- Estilos del Fieldset: .input-outline dentro de .comments-textarea-wrapper --- */
.comments-textarea-wrapper .input-outline { /* ¡Selector más específico! */
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    margin: 0;
    padding: 0 8px; 
    border: 1px solid #ccc; 
    border-radius: 8px; 
    pointer-events: none; 
    overflow: hidden; 
    transition: border-color 0.2s ease-out, border-width 0.2s ease-out; 
    z-index: 0; 
}

/* --- Estilos de la Leyenda: .input-legend dentro de .comments-textarea-wrapper --- */
.comments-textarea-wrapper .input-legend { /* ¡Selector más específico! */
    display: inline-block;
    padding: 0px; 
    font-size: 25px; 
    color: #333; 
    background-color: white; 
    margin-left: -8px; 
    line-height: 1; 
    transition: color 0.3s ease-in-out;
}

/* --- Estilos al Enfocar (Focus State) --- */
/* Cuando el contenedor específico está enfocado */
.comments-textarea-wrapper:focus-within .input-outline { /* ¡Selector más específico! */
    border-color: rgb(220, 112, 56); 
    border-width: 2px; 
}

/* Leyenda naranja al enfocar en el contenedor específico */
.comments-textarea-wrapper:focus-within .input-legend { /* ¡Selector más específico! */
    color: rgb(220, 112, 56);
}

/* --- Estilos del Placeholder (siguen siendo específicos por ID del textarea) --- */
textarea#coments::placeholder {
    color: #666;
    opacity: 1;
    transition: opacity 0.3s ease-in-out;
    font-size: 13px;
    
}

textarea#coments:focus::placeholder {
    opacity: 0; 
}

textarea#coments:not(:placeholder-shown)::placeholder {
    opacity: 0;
}


/* Estilos específicos para la flecha del select */
.outlined-input-container.select-variant select {
    background-repeat: no-repeat;
    background-position: right 12px center; 
    padding-right: 30px; 
}

/* Estilos para la etiqueta flotante ESTÁTICA */
.outlined-input-container label {
  position: absolute;
  top: 8px; 
  left: 10px;
  font-size: 0.75em; 
  color: #000; 
  background-color: #fff; 
  padding: 0 4px;
  pointer-events: none; 
  transition: color 0.2s ease-out;
  z-index: 2; 
}

/* Estilos para el borde delineado (fieldset) */
.input-outline {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  border: 1px solid #ccc; 
  border-radius: 8px;
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  overflow: hidden; 
  transition: border-color 0.2s ease-out, border-width 0.2s ease-out; 
  z-index: 0; 
}

/* Estilos para el recorte del borde (legend) ESTÁTICO */
.input-legend {
  float: unset; 
  width: auto;
  max-width: 100%; 
  padding: 0;
  height: auto; 
  overflow: visible; 
  visibility: visible; 
  transition: none; 
  white-space: nowrap; 
}

.input-legend span {
  font-size: 0.55em; 
  padding: 0 4px;
  visibility: inherit; 
  display: inline-block;
  margin-top: -5px; 
  
}



/* --- ESTILOS DE ENFOQUE/VALIDACIÓN (Color naranja de ejemplo) --- */

/* Cambiar el color del borde y grosor al enfocar cualquier input/textarea/select */
.outlined-input-container input:focus ~ .input-outline,
.outlined-input-container textarea:focus ~ .input-outline,
.outlined-input-container select:focus ~ .input-outline,

.outlined-input-container select:valid ~ .input-outline {
  border-color: rgb(220, 112, 56); 
  border-width: 2px; 
}

/* Cambiar el color de la etiqueta al enfocar cualquier input/textarea/select */
.outlined-input-container input:focus ~ label,
.outlined-input-container textarea:focus ~ label,
.outlined-input-container select:focus ~ label,

.outlined-input-container select:valid ~ label {
  color: rgb(220, 112, 56); 
}

/* ... (Todo tu CSS existente arriba, y las reglas anteriores de bootstrap-alert-fixed ya no son necesarias si solo usas SweetAlert2) ... */

/* Estilo personalizado para el popup de SweetAlert2 */
.swal2-custom-success-popup {
    background-color: rgb(220,112,56) !important; /* Tu color naranja para el fondo del popup */
    color: white !important; /* Color del texto dentro del popup */
    /* Puedes añadir más estilos si quieres, como border-radius, box-shadow, etc. */
}

/* Opcional: Asegurarte de que el texto dentro del popup sea blanco */
.swal2-custom-success-popup .swal2-title,
.swal2-custom-success-popup .swal2-html-container {
    color: white !important;
}

/* Estilo para el botón de confirmación de SweetAlert2 si no se define inline */
/* Si ya lo defines con confirmButtonColor en el JS, esto no es estrictamente necesario */
.swal2-confirm.swal2-styled {
    background-color: rgb(220,112,56) !important;
    border-color: rgb(220,112,56) !important;
}


/* Estilos Base para los botones del formulario */
.btn-cancel,
.btn-submit {
    padding: 10px 25px; 
    border-radius: 6px;
    font-size: 1em;
    cursor: pointer; 
    font-weight: 600;
}

/* Referidos.css */

/* Base styles for react-select components */
.react-select__control {
    border-radius: 4px !important; /* Adjust as per your input border-radius */
}

.react-select__control--is-focused {
    border-color: rgb(220,112,56) !important;
    box-shadow: 0 0 0 1px rgb(220,112,56) !important;
}

.react-select__value-container {
    padding-left: 14px;
    padding-right: 14px;
}

.react-select__placeholder {
    color: #aaa !important;
    padding: 0; /* Override default padding if necessary */
}

/* Adjust legend-like appearance for the placeholder when a value is present */
.react-select__single-value + .react-select__placeholder {
    transform: translateY(-18px) scale(0.75);
    transform-origin: top left;
    background-color: white; /* To simulate the cut-out */
    padding: 0 5px;
    margin-left: -5px;
}

/* Ensure the input-outline fieldset aligns correctly with react-select */
.react-select-container .input-outline {
    pointer-events: none; /* Prevent clicks on the fieldset */
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    position: absolute;
    border: 1px solid #ccc;
    border-radius: 4px; /* Match input border-radius */
    overflow: hidden; /* Hide overflow from legend */
    transition: border-color 0.2s ease-out;
}
#p{
    font-size: 12px;
}
.react-select-container .input-outline legend {
    visibility: hidden; /* Hide the default legend text, react-select handles it */
    max-width: 0.01px; /* collapse legend space */
    padding: 0;
}

/* Apply focus styles to the fieldset border for react-select */
.react-select-container .react-select__control--is-focused + .input-outline {
    border-color: rgb(220,112,56);
}

/* Specific styling for the textarea variant */
.btn-cancel {
    transition: all 0.3s ease;
    background-color: rgb(48, 192, 209); 
    color: #fff; 
    border: 2px solid rgb(48, 192, 209); 
}

.btn-cancel:hover {
    transform: translateY(-2px);
    background-color: #fff; 
    color: rgb(48, 192, 209); 
    box-shadow:0 4px 8px rgb(48, 192, 209) ;
}


/* Estilos para el botón "Submit" */
.btn-submit {
    transition: all 0.3s ease; 
    background-color: rgb(220, 112, 56); 
    color: white; 
    border: 2px solid rgb(220, 112, 56);
    
    
}

.btn-submit:hover {
  transform: translateY(-2px); 
  color:rgb(220, 112, 56) ;
  border: solid 2px rgb(220, 112, 56);
  background-color: transparent; 
  box-shadow: 0 4px 8px rgb(220, 112, 56); 
}

.select-variant.country-code-select {
  position: relative;
  flex-grow: 1; /* Permite que ocupe espacio si está en un flex container */
}

.select-variant.country-code-select .custom-dropdown-menu {
  list-style: none; /* Elimina los puntos de la lista */
  padding: 0;
  margin: 0;
  position: absolute; /* Posiciona el menú sobre otros elementos */
  top: 100%; /* Coloca el menú justo debajo del input */
  left: 0;
  width: 100%;
  max-height: 200px; /* Limita la altura y añade scroll si hay muchas opciones */
  overflow-y: auto;
  border: 1px solid #ccc;
  border-top: none; /* Estéticamente, para que no se vea doble borde */
  background-color: white;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1); /* Sombra para darle profundidad */
  z-index: 1000; /* Asegura que esté por encima de otros elementos */
  border-radius: 0 0 4px 4px;
}

.select-variant.country-code-select.is-open::after {
  transform: translateY(-50%) rotate(180deg);
}
.select-variant.country-code-select .custom-dropdown-item {
  padding: 10px;
  cursor: pointer;
  white-space: nowrap; /* Evita que el texto se rompa */
  overflow: hidden;
  text-overflow: ellipsis; /* Añade puntos suspensivos si el texto es muy largo */
}
.select-variant.country-code-select .custom-dropdown-item:hover {
  background-color: #f0f0f0;
}
.select-variant.country-code-select::after {
  content: '▼'; /* La flecha por defecto apunta hacia abajo */
  position: absolute;
  right: 15px; /* Ajusta la posición a la derecha */
  top: 50%;
  transform: translateY(-50%); /* Centra verticalmente */
  pointer-events: none; /* Asegura que el clic pase a través del ícono al input */
  color: #888; /* Color de la flecha */
  font-size: 0.8em; /* Tamaño de la flecha */
  transition: transform 0.3s ease; /* Transición suave para la rotación */
}


/* Nueva regla: Rota la flecha cuando el contenedor tiene la clase 'is-open' */
.select-variant.country-code-select.is-open::after {
    transform: translateY(-50%) rotate(180deg);
}
.select-variant.country-code-select::after {
    /* ... otras propiedades ... */
    transition: transform 0.3s ease; /* ¡Esta es crucial! */
}

@media (max-width: 768px) {
    /* El grid de 2 columnas se convierte en 1 columna en pantallas pequeñas */
    .referral-form-grid {
        grid-template-columns: 1fr;
        padding: 15px; /* Reduce el padding general */
    }

    /* El modal se ajusta mejor al ancho en pantallas pequeñas */
    .form-modal-content {
        width: 95%;
    }

    /* Los campos dentro de las filas ocupan todo el ancho disponible */
    .form-row .outlined-input-container {
        flex: 1 1 100%;
        min-width: unset; /* Anula el min-width para que puedan encogerse más */
    }

  
    .form-row.phone-section .country-code-select {
        flex: 0 0 100px;
    }

    .form-row.phone-section .phone-input {
        flex: 1;
    }

     .button-collection button {
        width: 100%;
    } 
     
}

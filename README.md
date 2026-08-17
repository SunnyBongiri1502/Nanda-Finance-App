# Nanda-Finance-App
Nanda Finance Loan App
import React, { useState } from "react";
import {
  SafeAreaView,
  View,
  Text,
  TextInput,
  TouchableOpacity,
  StyleSheet,
  ScrollView,
  Alert,
} from "react-native";

export default function App() {
  const [page, setPage] = useState("login");
  const [language, setLanguage] = useState("English");
  const [loanType, setLoanType] = useState("");
  const [userId, setUserId] = useState("");
  const [password, setPassword] = useState("");
  const [name, setName] = useState("");
  const [mobile, setMobile] = useState("");

  const isHindi = language === "Hindi";

  const text = {
    loginTitle: isHindi ? "लॉगिन करें" : "Login",
    userId: isHindi ? "यूज़र ID" : "User ID",
    password: isHindi ? "पासवर्ड" : "Password",
    login: isHindi ? "लॉगिन" : "Login",
    languageTitle: isHindi ? "भाषा चुनें" : "Choose Language",
    loanTitle: isHindi ? "लोन का प्रकार चुनें" : "Choose Loan Type",
    personal: isHindi ? "पर्सनल लोन" : "Personal Loan",
    business: isHindi ? "बिज़नेस लोन" : "Business Loan",
    property: isHindi ? "प्रॉपर्टी लोन" : "Property Loan",
    detailsTitle: isHindi ? "अपनी जानकारी भरें" : "Enter Your Details",
    name: isHindi ? "पूरा नाम" : "Full Name",
    mobile: isHindi ? "मोबाइल नंबर" : "Mobile Number",
    process: isHindi ? "प्रोसेस करें" : "Process",
    doneTitle: isHindi ? "फाइल सबमिट हो गई!" : "File Submitted!",
    doneMessage: isHindi
      ? "आपकी फाइल ओनर के पास भेज दी गई है। आपको जल्द ही कॉल आ जाएगा।"
      : "Your file has been sent to the file owner. You will receive a call soon.",
    home: isHindi ? "होम" : "Home",
    apply: isHindi ? "लोन के लिए आवेदन करें" : "Apply for Loan",
    status: isHindi ? "एप्लीकेशन स्टेटस" : "Application Status",
    help: isHindi ? "मदद / संपर्क" : "Help / Contact",
    logout: isHindi ? "लॉगआउट" : "Logout",
  };

  const goLogin = () => {
    if (!userId.trim() || !password.trim()) {
      Alert.alert(
        isHindi ? "जानकारी भरें" : "Missing Information",
        isHindi
          ? "यूज़र ID और पासवर्ड डालें।"
          : "Please enter User ID and Password."
      );
      return;
    }

    setPage("language");
  };

  const selectLanguage = (lang) => {
    setLanguage(lang);
    setPage("loan");
  };

  const selectLoan = (loan) => {
    setLoanType(loan);
    setPage("details");
  };

  const submitDetails = () => {
    if (!name.trim()) {
      Alert.alert(
        isHindi ? "नाम डालें" : "Enter Name",
        isHindi ? "अपना पूरा नाम डालें।" : "Please enter your full name."
      );
      return;
    }

    if (!/^[0-9]{10}$/.test(mobile)) {
      Alert.alert(
        isHindi ? "मोबाइल नंबर गलत है" : "Invalid Mobile",
        isHindi
          ? "10 अंकों का मोबाइल नंबर डालें।"
          : "Please enter a valid 10-digit mobile number."
      );
      return;
    }

    setPage("done");
  };

  const goHome = () => {
    setPage("home");
  };

  const logout = () => {
    setUserId("");
    setPassword("");
    setName("");
    setMobile("");
    setLoanType("");
    setPage("login");
  };

  const Header = ({ title }) => (
    <View style={styles.header}>
      <Text style={styles.headerTitle}>{title}</Text>
    </View>
  );

  const Button = ({ title, onPress, secondary = false }) => (
    <TouchableOpacity
      style={[styles.button, secondary && styles.secondaryButton]}
      onPress={onPress}
      activeOpacity={0.8}
    >
      <Text
        style={[
          styles.buttonText,
          secondary && styles.secondaryButtonText,
        ]}
      >
        {title}
      </Text>
    </TouchableOpacity>
  );

  if (page === "login") {
    return (
      <SafeAreaView style={styles.container}>
        <ScrollView contentContainerStyle={styles.centerContent}>
          <View style={styles.logoCircle}>
            <Text style={styles.logoText}>₹</Text>
          </View>

          <Text style={styles.appName}>Finance</Text>
          <Text style={styles.subtitle}>
            Simple Loan Application
          </Text>

          <View style={styles.card}>
            <Text style={styles.title}>{text.loginTitle}</Text>

            <Text style={styles.label}>{text.userId}</Text>
            <TextInput
              style={styles.input}
              placeholder={text.userId}
              value={userId}
              onChangeText={setUserId}
              autoCapitalize="none"
            />

            <Text style={styles.label}>{text.password}</Text>
            <TextInput
              style={styles.input}
              placeholder={text.password}
              value={password}
              onChangeText={setPassword}
              secureTextEntry
            />

            <Button title={text.login} onPress={goLogin} />
          </View>
        </ScrollView>
      </SafeAreaView>
    );
  }

  if (page === "language") {
    return (
      <SafeAreaView style={styles.container}>
        <Header title={text.languageTitle} />

        <View style={styles.pageContent}>
          <Text style={styles.bigTitle}>
            {isHindi ? "अपनी भाषा चुनें" : "Select Your Language"}
          </Text>

          <Button
            title="🇮🇳  हिंदी"
            onPress={() => selectLanguage("Hindi")}
          />

          <Button
            title="🇬🇧  English"
            onPress={() => selectLanguage("English")}
          />
        </View>
      </SafeAreaView>
    );
  }

  if (page === "loan") {
    return (
      <SafeAreaView style={styles.container}>
        <Header title={text.loanTitle} />

        <View style={styles.pageContent}>
          <Text style={styles.bigTitle}>{text.loanTitle}</Text>

          <TouchableOpacity
            style={styles.loanCard}
            onPress={() => selectLoan("Personal Loan")}
          >
            <Text style={styles.loanIcon}>👤</Text>
            <View style={styles.loanTextBox}>
              <Text style={styles.loanTitle}>{text.personal}</Text>
              <Text style={styles.loanDescription}>
                {isHindi
                  ? "अपनी व्यक्तिगत जरूरतों के लिए"
                  : "For your personal needs"}
              </Text>
            </View>
            <Text style={styles.arrow}>›</Text>
          </TouchableOpacity>

          <TouchableOpacity
            style={styles.loanCard}
            onPress={() => selectLoan("Business Loan")}
          >
            <Text style={styles.loanIcon}>🏢</Text>
            <View style={styles.loanTextBox}>
              <Text style={styles.loanTitle}>{text.business}</Text>
              <Text style={styles.loanDescription}>
                {isHindi
                  ? "बिज़नेस के लिए फाइनेंस"
                  : "Finance for your business"}
              </Text>
            </View>
            <Text style={styles.arrow}>›</Text>
          </TouchableOpacity>

          <TouchableOpacity
            style={styles.loanCard}
            onPress={() => selectLoan("Property Loan")}
          >
            <Text style={styles.loanIcon}>🏠</Text>
            <View style={styles.loanTextBox}>
              <Text style={styles.loanTitle}>{text.property}</Text>
              <Text style={styles.loanDescription}>
                {isHindi
                  ? "प्रॉपर्टी से संबंधित लोन"
                  : "Loan against property"}
              </Text>
            </View>
            <Text style={styles.arrow}>›</Text>
          </TouchableOpacity>
        </View>
      </SafeAreaView>
    );
  }

  if (page === "details") {
    return (
      <SafeAreaView style={styles.container}>
        <Header title={text.detailsTitle} />

        <ScrollView contentContainerStyle={styles.pageContent}>
          <View style={styles.selectedLoan}>
            <Text style={styles.selectedLabel}>
              {isHindi ? "चुना गया लोन" : "Selected Loan"}
            </Text>
            <Text style={styles.selectedValue}>{loanType}</Text>
          </View>

          <Text style={styles.label}>{text.name}</Text>
          <TextInput
            style={styles.input}
            placeholder={text.name}
            value={name}
            onChangeText={setName}
          />

          <Text style={styles.label}>{text.mobile}</Text>
          <TextInput
            style={styles.input}
            placeholder="10 digit mobile number"
            value={mobile}
            onChangeText={setMobile}
            keyboardType="phone-pad"
            maxLength={10}
          />

          <Button title={text.process} onPress={submitDetails} />

          <Text style={styles.smallNote}>
            {isHindi
              ? "आपकी जानकारी सुरक्षित रखी जाएगी।"
              : "Your information will be handled securely."}
          </Text>
        </ScrollView>
      </SafeAreaView>
    );
  }

  if (page === "done") {
    return (
      <SafeAreaView style={styles.container}>
        <View style={styles.doneContent}>
          <View style={styles.successCircle}>
            <Text style={styles.check}>✓</Text>
          </View>

          <Text style={styles.doneTitle}>{text.doneTitle}</Text>

          <Text style={styles.doneMessage}>{text.doneMessage}</Text>

          <View style={styles.fileBox}>
            <Text style={styles.fileRow}>
              {isHindi ? "लोन प्रकार:" : "Loan Type:"}
            </Text>
            <Text style={styles.fileValue}>{loanType}</Text>

            <Text style={styles.fileRow}>
              {isHindi ? "नाम:" : "Name:"}
            </Text>
            <Text style={styles.fileValue}>{name}</Text>

            <Text style={styles.fileRow}>
              {isHindi ? "मोबाइल:" : "Mobile:"}
            </Text>
            <Text style={styles.fileValue}>{mobile}</Text>
          </View>

          <Button title={text.home} onPress={goHome} />
        </View>
      </SafeAreaView>
    );
  }

  if (page === "home") {
    return (
      <SafeAreaView style={styles.container}>
        <Header title={text.home} />

        <ScrollView contentContainerStyle={styles.homeContent}>
          <View style={styles.welcomeCard}>
            <Text style={styles.welcomeTitle}>
              {isHindi ? "स्वागत है!" : "Welcome!"}
            </Text>
            <Text style={styles.welcomeText}>
              {name
                ? `${name}, ${
                    isHindi
                      ? "आपका स्वागत है।"
                      : "welcome to Finance."
                  }`
                : isHindi
                ? "लोन की जानकारी प्राप्त करें।"
                : "Get information about loans."}
            </Text>
          </View>

          <TouchableOpacity
            style={styles.homeCard}
            onPress={() => setPage("loan")}
          >
            <Text style={styles.homeIcon}>💰</Text>
            <View style={styles.homeTextBox}>
              <Text style={styles.homeTitle}>{text.apply}</Text>
              <Text style={styles.homeDescription}>
                {isHindi
                  ? "अपनी जरूरत के अनुसार लोन चुनें"
                  : "Choose a loan according to your needs"}
              </Text>
            </View>
            <Text style={styles.arrow}>›</Text>
          </TouchableOpacity>

          <TouchableOpacity
            style={styles.homeCard}
            onPress={() =>
              Alert.alert(
                text.status,
                isHindi
                  ? "आपकी फाइल प्रोसेस में है।"
                  : "Your file is being processed."
              )
            }
          >
            <Text style={styles.homeIcon}>📋</Text>
            <View style={styles.homeTextBox}>
              <Text style={styles.homeTitle}>{text.status}</Text>
              <Text style={styles.homeDescription}>
                {isHindi
                  ? "अपनी फाइल का स्टेटस देखें"
                  : "Check your application status"}
              </Text>
            </View>
            <Text style={styles.arrow}>›</Text>
          </TouchableOpacity>

          <TouchableOpacity
            style={styles.homeCard}
            onPress={() =>
              Alert.alert(
                text.help,
                isHindi
                  ? "हमारी टीम जल्द ही आपसे संपर्क करेगी।"
                  : "Our team will contact you soon."
              )
            }
          >
            <Text style={styles.homeIcon}>☎️</Text>
            <View style={styles.homeTextBox}>
              <Text style={styles.homeTitle}>{text.help}</Text>
              <Text style={styles.homeDescription}>
                {isHindi
                  ? "सहायता के लिए संपर्क करें"
                  : "Contact us for help"}
              </Text>
            </View>
            <Text style={styles.arrow}>›</Text>
          </TouchableOpacity>

          <Button
            title={text.logout}
            onPress={logout}
            secondary
          />
        </ScrollView>
      </SafeAreaView>
    );
  }

  return null;
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: "#F5F7FB",
  },

  centerContent: {
    flexGrow: 1,
    justifyContent: "center",
    padding: 22,
  },

  pageContent: {
    padding: 22,
  },

  homeContent: {
    padding: 20,
    paddingBottom: 40,
  },

  doneContent: {
    flex: 1,
    justifyContent: "center",
    alignItems: "center",
    padding: 24,
  },

  logoCircle: {
    width: 82,
    height: 82,
    borderRadius: 41,
    backgroundColor: "#155EEF",
    justifyContent: "center",
    alignItems: "center",
    alignSelf: "center",
    marginBottom: 15,
  },

  logoText: {
    color: "#FFFFFF",
    fontSize: 42,
    fontWeight: "800",
  },

  appName: {
    fontSize: 32,
    fontWeight: "800",
    textAlign: "center",
    color: "#111827",
  },

  subtitle: {
    fontSize: 15,
    textAlign: "center",
    color: "#6B7280",
    marginTop: 5,
    marginBottom: 25,
  },

  card: {
    backgroundColor: "#FFFFFF",
    borderRadius: 20,
    padding: 20,
    shadowOpacity: 0.08,
    shadowRadius: 12,
    elevation: 3,
  },

  header: {
    backgroundColor: "#155EEF",
    paddingHorizontal: 20,
    paddingVertical: 18,
  },

  headerTitle: {
    color: "#FFFFFF",
    fontSize: 21,
    fontWeight: "800",
  },

  title: {
    fontSize: 24,
    fontWeight: "800",
    color: "#111827",
    marginBottom: 22,
  },

  bigTitle: {
    fontSize: 23,
    fontWeight: "800",
    color: "#111827",
    marginBottom: 25,
  },

  label: {
    fontSize: 14,
    fontWeight: "700",
    color: "#374151",
    marginBottom: 8,
    marginTop: 8,
  },

  input: {
    height: 52,
    borderWidth: 1,
    borderColor: "#D1D5DB",
    borderRadius: 12,
    backgroundColor: "#FFFFFF",
    paddingHorizontal: 15,
    fontSize: 16,
    color: "#111827",
    marginBottom: 10,
  },

  button: {
    height: 53,
    borderRadius: 13,
    backgroundColor: "#155EEF",
    justifyContent: "center",
    alignItems: "center",
    marginTop: 18,
  },

  buttonText: {
    color: "#FFFFFF",
    fontSize: 16,
    fontWeight: "800",
  },

  secondaryButton: {
    backgroundColor: "#FFFFFF",
    borderWidth: 1,
    borderColor: "#D1D5DB",
  },

  secondaryButtonText: {
    color: "#374151",
  },

  loanCard: {
    backgroundColor: "#FFFFFF",
    borderRadius: 17,
    padding: 18,
    marginBottom: 15,
    flexDirection: "row",
    alignItems: "center",
    elevation: 2,
  },

  loanIcon: {
    fontSize: 31,
    marginRight: 15,
  },

  loanTextBox: {
    flex: 1,
  },

  loanTitle: {
    fontSize: 17,
    fontWeight: "800",
    color: "#111827",
  },

  loanDescription: {
    fontSize: 13,
    color: "#6B7280",
    marginTop: 4,
  },

  arrow: {
    fontSize: 30,
    color: "#9CA3AF",
  },

  selectedLoan: {
    backgroundColor: "#EAF1FF",
    borderRadius: 14,
    padding: 16,
    marginBottom: 18,
  },

  selectedLabel: {
    fontSize: 12,
    color: "#5B6472",
    fontWeight: "600",
  },

  selectedValue: {
    fontSize: 18,
    fontWeight: "800",
    color: "#155EEF",
    marginTop: 4,
  },

  smallNote: {
    textAlign: "center",
    color: "#6B7280",
    fontSize: 12,
    marginTop: 15,
  },

  successCircle: {
    width: 90,
    height: 90,
    borderRadius: 45,
    backgroundColor: "#16A34A",
    justifyContent: "center",
    alignItems: "center",
    marginBottom: 22,
  },

  check: {
    color: "#FFFFFF",
    fontSize: 55,
    fontWeight: "800",
  },

  doneTitle: {
    fontSize: 27,
    fontWeight: "800",
    color: "#111827",
    textAlign: "center",
  },

  doneMessage: {
    fontSize: 16,
    lineHeight: 24,
    color: "#6B7280",
    textAlign: "center",
    marginTop: 12,
    marginBottom: 20,
  },

  fileBox: {
    width: "100%",
    backgroundColor: "#FFFFFF",
    borderRadius: 15,
    padding: 18,
    marginBottom: 10,
  },

  fileRow: {
    fontSize: 12,
    color: "#6B7280",
    marginTop: 5,
  },

  fileValue: {
    fontSize: 16,
    fontWeight: "700",
    color: "#111827",
    marginBottom: 5,
  },

  welcomeCard: {
    backgroundColor: "#155EEF",
    borderRadius: 20,
    padding: 22,
    marginBottom: 20,
  },

  welcomeTitle: {
    color: "#FFFFFF",
    fontSize: 26,
    fontWeight: "800",
  },

  welcomeText: {
    color: "#E5EDFF",
    fontSize: 15,
    marginTop: 6,
  },

  homeCard: {
    backgroundColor: "#FFFFFF",
    borderRadius: 17,
    padding: 18,
    marginBottom: 13,
    flexDirection: "row",
    alignItems: "center",
    elevation: 2,
  },

  homeIcon: {
    fontSize: 29,
    marginRight: 15,
  },

  homeTextBox: {
    flex: 1,
  },

  homeTitle: {
    fontSize: 16,
    fontWeight: "800",
    color: "#111827",
  },

  homeDescription: {
    fontSize: 12,
    color: "#6B7280",
    marginTop: 4,
  },
});
